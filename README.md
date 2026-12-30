# AURALIS

AURALIS is an international document-reading web app. It connects to the AURALIS Supabase project.

## Current MVP
- Email/password sign-up and sign-in through Supabase Auth.
- Password reset email request.
- Private PDF, DOCX and TXT uploads (50 MB maximum).
- Text extraction in the browser for selectable-text PDFs, DOCX and TXT.
- Personal document library and browser voice playback.
- Read-only administrator overview for the configured administrator account.

## Supabase
The frontend uses only the Supabase publishable key. Never put a service-role or secret key in this repository.

Project URL: https://gvepnshrraegiemiaaba.supabase.co

The database schema, storage buckets, RLS policies and account-creation trigger must already be applied in Supabase.

## Important current limitations
- MP3/audio-file generation and downloads are not implemented. Playback currently uses the speech voices available in the user's browser/device.
- Payment provider integration is not implemented. The planned price is 1,500 XAF/month after a 4-day trial; no payment is collected by this MVP.
- OCR for scanned PDFs, EPUB import, user email display in the admin list, and admin account-management actions are not yet implemented.
- Email delivery and redirect URLs must be configured and tested in Supabase Auth before public launch.
- This is an initial MVP and must be tested on mobile and desktop before production use.

## Publish on GitHub Pages
In the repository settings, open **Pages**, choose **Deploy from a branch**, select branch **main** and folder **/(root)**, then save. The site will be published at:
https://prongs2035-arch.github.io/Auralis/

## Security
Access to user data is enforced by Supabase Row Level Security. The administrator's read access is enforced by the database policy, not only by the interface. Keep the Supabase service-role key private.
