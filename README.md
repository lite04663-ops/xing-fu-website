# Xing Fu Services Marketplace

A mobile-friendly Supabase-backed marketplace for ordinary, non-sexual services.

## Pages
Home, Explore, Categories, Sign in, Register, Provider dashboard, Customer dashboard, Messages, Account, Admin.

## Backend
Uses the existing Supabase project and its `xingfu_profiles`, `xingfu_services`, `xingfu_bookings`, `xingfu_messages`, `xingfu_admins`, and `xingfu_moderation_log` tables. Row-level security is enforced by Supabase policies. The frontend uses only the public publishable key.

## Important setup
- In Supabase Authentication, configure the site's URL and allowed redirect URLs to include the published GitHub Pages URL.
- Enable email/password authentication.
- Set a user's role to `provider` through their account profile to publish listings.
- Public image URLs are currently supported; direct file upload/storage still needs a private Supabase Storage bucket and policies.
- This site is for ordinary non-sexual services only. It does not facilitate paid sexual services or transactions.

GitHub Pages publishes the `main` branch root. Refresh the site after deployment; if an older version remains, clear the browser cache or reopen in a private tab.
