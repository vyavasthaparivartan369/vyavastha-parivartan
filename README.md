# व्यवस्था परिवर्तन

Hindi-first public community platform prototype, now connected to Supabase for real email/password authentication and membership applications.

## Live deployment
- Website: https://vyavastha-parivartan.onrender.com
- GitHub: https://github.com/vyavasthaparivartan369/vyavastha-parivartan

## Backend
- Supabase project: `vyavastha-parivartan`
- Region: Mumbai, India (`ap-south-1`)
- Authentication: email + password
- Database tables: `profiles`, `membership_applications`
- Row Level Security is enabled on both tables.
- Membership applications can be submitted by authenticated users and viewed by their owner. Admin policies require the trusted `app_metadata.role = admin` claim.
- The browser uses only the Supabase publishable key. Never put a service-role/secret key in this repository or browser code.

## Admin setup
Promote the first administrator from the Supabase SQL editor only after confirming the exact account email. Replace the placeholder below with that account's email:
```sql
update auth.users
set raw_app_meta_data = coalesce(raw_app_meta_data, '{}'::jsonb) || '{"role":"admin"}'::jsonb
where email = 'REPLACE-WITH-ADMIN-EMAIL';
```
Then sign out and sign back in so the account receives a refreshed JWT. Do not use editable user metadata for roles.

## Current functionality
- Responsive Hindi-first landing page, principles, source-linked knowledge center and community marketplace listings.
- Member dashboard for membership application status and the user's own marketplace listings.
- Installable PWA shell with a service worker for basic offline page loading.
- Real email/password sign-up, login and logout using Supabase Auth.
- Authenticated membership application submission to the database.
- Admin application review UI with approve/reject actions, protected by database RLS.
- Light/dark theme.

## Still to do
- Full verified translations for all 22 Eighth Schedule languages (the language selector is not a translation system).
- Google Sheets archive/export automation. No records are automatically moved or deleted yet.
- Full verified translations for all 22 Eighth Schedule languages (the selector lists them, but the complete translation system is not yet implemented).
- Marketplace messaging, moderation workflows, notifications and transaction handling.
- Dedicated privacy/terms pages, consent flows and production security review.
- Upload and add the final approved brand logo; the current app icon is temporary.

## Data safety and free-tier limits
This project currently uses the Supabase Free plan. Free tiers have quotas and may pause or restrict service when limits are reached; they are not unlimited storage. Google Sheets archival is not configured yet. Before enabling archival, implement verified export, row counts/checksums, retry handling and a recoverable backup; never delete source rows until export is confirmed. Google Sheets also has cell and API quotas.

## Render
The site is deployed as a Static Site from branch `main`, publishing `.` with auto-deploy enabled.
