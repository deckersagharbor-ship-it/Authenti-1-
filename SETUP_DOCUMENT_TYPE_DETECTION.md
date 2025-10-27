# Automatic ID Document Type Detection Setup

This guide shows how to add automatic document type detection (passport, driver's license, national ID, etc.) to the age verification system.

## Database Schema Update

The `id_type` column already exists in the `age_verifications` table from previous updates.

## Edge Function Update

Update your `verify-age` Supabase Edge Function with the following code:

```typescript
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

// Document type detection patterns
const DOCUMENT_PATTERNS = {
  passport: [
    /passport/i,
    /passeport/i,
    /pasaporte/i,
    /reisepass/i,
    /\bP\s*<\s*[A-Z]{3}/i, // MRZ code
    /passport\s*no/i,
    /document\s*no/i
  ],
  drivers_license: [
    /driver'?s?\s*licen[cs]e/i,
    /permis\s*de\s*conduire/i,
    /licencia\s*de\s*conducir/i,
    /führerschein/i,
    /\bDL\b/i,
    /operator\s*licen[cs]e/i,
    /class\s*[A-D]/i
  ],
  national_id: [
    /national\s*id/i,
    /identity\s*card/i,
    /carte\s*d'identité/i,
    /cédula/i,
    /personalausweis/i,
    /dni/i,
    /citizen\s*card/i,
    /\bNIC\b/i
  ],
  residence_permit: [
    /residence\s*permit/i,
    /green\s*card/i,
    /permanent\s*resident/i,
    /titre\s*de\s*séjour/i
  ]
}

// Validation rules by document type
const VALIDATION_RULES = {
  passport: {
    minAge: 18,
    expiryRequired: true,
    expiryGracePeriod: 0 // No grace period for passports
  },
  drivers_license: {
    minAge: 18,
    expiryRequired: true,
    expiryGracePeriod: 30 // 30 days grace period
  },
  national_id: {
    minAge: 18,
    expiryRequired: false, // Some national IDs don't expire
    expiryGracePeriod: 90
  },
  residence_permit: {
    minAge: 18,
    expiryRequired: true,
    expiryGracePeriod: 0
  }
}

function detectDocumentType(text: string): string {
  for (const [docType, patterns] of Object.entries(DOCUMENT_PATTERNS)) {
    for (const pattern of patterns) {
      if (pattern.test(text)) {
        return docType
      }
    }
  }
  return 'unknown'
}

function validateExpiry(expiryDate: Date | null, docType: string): { valid: boolean, reason?: string } {
  const rules = VALIDATION_RULES[docType] || VALIDATION_RULES.national_id
  
  if (!expiryDate && rules.expiryRequired) {
    return { valid: false, reason: 'Expiry date required but not found' }
  }
  
  if (expiryDate) {
    const today = new Date()
    const gracePeriodDate = new Date(today)
    gracePeriodDate.setDate(gracePeriodDate.getDate() - rules.expiryGracePeriod)
    
    if (expiryDate < gracePeriodDate) {
      return { valid: false, reason: `${docType} expired on ${expiryDate.toISOString().split('T')[0]}` }
    }
  }
  
  return { valid: true }
}

serve(async (req) => {
  // ... existing AWS Rekognition setup ...
  
  // Extract text with Rekognition
  const textResult = await rekognition.detectText({
    Image: { Bytes: imageBuffer }
  }).promise()
  
  const extractedText = textResult.TextDetections
    ?.map(t => t.DetectedText)
    .join(' ') || ''
  
  // Detect document type
  const documentType = detectDocumentType(extractedText)
  
  // ... existing date extraction logic ...
  
  // Validate expiry based on document type
  const expiryValidation = validateExpiry(expiryDate, documentType)
  
  if (!expiryValidation.valid) {
    return new Response(
      JSON.stringify({
        success: false,
        error: expiryValidation.reason,
        documentType
      }),
      { headers: { 'Content-Type': 'application/json' } }
    )
  }
  
  // Store results with document type
  const { data, error } = await supabase
    .from('age_verifications')
    .insert({
      user_id: userId,
      profile_id: profileId,
      id_document_url: documentUrl,
      extracted_text: extractedText,
      extracted_dob: dobString,
      calculated_age: age,
      face_match_confidence: faceMatchScore,
      expiry_date: expiryString,
      is_expired: !expiryValidation.valid,
      detected_country: detectedCountry,
      id_type: documentType,
      status: age >= 18 ? 'approved' : 'rejected'
    })
  
  return new Response(
    JSON.stringify({ success: true, documentType, age }),
    { headers: { 'Content-Type': 'application/json' } }
  )
})
```

## Deploy the Updated Function

```bash
supabase functions deploy verify-age
```

The system now automatically detects document types and applies appropriate validation rules!
