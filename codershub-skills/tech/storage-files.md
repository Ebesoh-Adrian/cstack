---
name: codershub-storage
description: >
  Sub-skill for Supabase Storage at CodersHub — managing file uploads,
  certificates, avatars, pitch decks, design assets, and research PDFs.
  Trigger on: "file upload", "storage", "Supabase Storage", "avatar upload",
  "certificate PDF", "pitch deck upload", "image upload", "bucket",
  "file management", "download link", "signed URL".
---
# Supabase Storage Sub-Skill

## Storage Buckets
| Bucket | Access | Contents |
|---|---|---|
| `avatars` | Public | User profile pictures |
| `certificates` | Private (owner + admin) | DevCore completion certificates |
| `assignments` | Private (owner + arm_admin) | Student assignment file submissions |
| `pitch-decks` | Private (owner + labs_admin) | Labs startup pitch decks |
| `design-assets` | Private (owner + designhub) | DesignHub client deliverables |
| `publications` | Public | TechSpire research PDFs |
| `event-media` | Public | Event photos, recordings |

## Upload Pattern (Next.js + Supabase)
```typescript
// Upload avatar
async function uploadAvatar(userId: string, file: File) {
  const ext = file.name.split('.').pop()
  const path = `${userId}/avatar.${ext}`
  const { data, error } = await supabase.storage
    .from('avatars')
    .upload(path, file, { upsert: true, contentType: file.type })
  if (error) throw error
  const { data: { publicUrl } } = supabase.storage
    .from('avatars').getPublicUrl(path)
  return publicUrl
}
```

## File Validation Rules
- Avatars: max 2MB, JPG/PNG/WebP only
- Certificates: PDF only, generated server-side (not uploaded by users)
- Assignments: max 50MB, PDF/ZIP/common code formats
- Pitch decks: max 20MB, PDF/PPT/PPTX only
- Publications: max 30MB, PDF only

## Signed URLs (for private files)
```typescript
const { data } = await supabase.storage
  .from('certificates')
  .createSignedUrl(`${userId}/cohort-3.pdf`, 3600) // 1 hour expiry
```

## Certificate Generation (Server-side)
```typescript
// supabase/functions/generate-certificate/index.ts
// Uses @pdf-lib/fontkit + PDFLib to generate
// Triggered on: enrollment.status = 'completed'
// Stores in: certificates/${userId}/${cohortId}.pdf
// Updates: enrollments.certificate_url
```

## Storage RLS Policies
```sql
-- Users can upload their own avatar
CREATE POLICY "Upload own avatar" ON storage.objects
  FOR INSERT WITH CHECK (bucket_id = 'avatars' AND auth.uid()::text = (storage.foldername(name))[1]);
-- Public can read avatars
CREATE POLICY "Public avatars" ON storage.objects
  FOR SELECT USING (bucket_id = 'avatars');
```
