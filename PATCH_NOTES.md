# Dr.Nodu app - patch notes

## Fixed

1. DOCX cloud sync no longer converts the entire file to one giant Base64 string.
   - Uses Firestore native `Bytes` chunks.
   - 700 KiB chunks, bounded concurrent writes.
   - Upload status is marked `uploading` then `ready` only after all chunks are present.
   - Backward-compatible with older Base64 chunk files already stored in Firestore.

2. Mobile DOCX rendering memory usage reduced.
   - `docx-preview` now uses object URLs instead of Base64 URLs for embedded images/fonts.
   - The viewer resets its active Blob whenever the selected document changes, preventing the previous DOCX from leaking into the next document.

3. DOCX import no longer silently reports success if cloud upload failed.
   - When authenticated, cloud upload result is checked.
   - Failed cloud upload is surfaced as an error instead of pretending the file is synced.

4. Safer first-time migration from older local-only versions.
   - If the account has no meaningful cloud data and this device has real local documents/cards, local data is migrated once before cloud listeners become authoritative.
   - A schema marker prevents normal cloud deletions from being re-uploaded every startup.

5. Folder deletion fixed.
   - Deletes nested descendants recursively, not only one level.
   - Reassigned document folder IDs are persisted to Firestore.

6. Flashcard deletion fixed.
   - Deleted flashcards are now deleted from Firestore instead of reappearing on another device.

7. Force-overwrite cloud made truthful and cleaner.
   - Removes remote documents/folders/cards that are not in the current local state.
   - Removes orphaned DOCX cloud chunks for deleted documents.
   - Reports DOCX upload failures instead of always showing success.

8. Manual cloud pull now treats an empty cloud document/card list as meaningful and clears stale local data.

9. Removed the hard-coded shared demo account/password from the authentication UI.

10. Blank-screen resilience.
    - App is lazy-loaded behind an Error Boundary.
    - Render/module initialization failures show an actionable error screen instead of a blank app.

## Validation performed

- Parsed/transpiled all `.ts` and `.tsx` sources with TypeScript 5.8.3: 0 syntax/transpile errors.
- Full Vite production build was not executed because npm dependencies were unavailable in the sandbox cache and registry installation was not available.

## Important architecture note

This patch intentionally keeps DOCX binary storage in Firestore rather than moving to Firebase Storage automatically. Cloud Storage for Firebase currently requires a Blaze billing plan, while the existing project appears designed around Firestore. For large DOCX libraries, Firebase Storage is still the more natural file-storage architecture if billing is acceptable.

11. Safe delete-all action added.
    - A double-confirmed "Xóa toàn bộ tài liệu" action removes all document metadata and DOCX cloud chunks while preserving the folder structure.
    - It also marks cloud sync initialized so stale local data is not automatically migrated back after deletion.
