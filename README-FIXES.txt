WORK FLOW FIX PACKAGE

1. Keep the existing site design and upload the files in this folder to the root of your Work-Flow repository, replacing the matching files.
2. First run your existing work_flow_portal.sql in Supabase if it has not already been run. It creates profiles, jobs, applications, reviews, storage bucket and helper functions.
3. Then run the updated applications.sql from this package in Supabase SQL Editor. It upgrades the applications table and hardens application/review/CV access policies.
4. Ensure supabase-config.js exists in the site root and contains the Supabase Project URL and anon/publishable key. Never put the service_role key in browser code.
5. Ensure portal.js, portal.css, logo.png and all other existing site files remain in the repository; this package only replaces the supplied files and does not delete other files.
6. Test with separate candidate, employer and admin accounts. Set a trusted user's role in Supabase SQL Editor, e.g. UPDATE public.profiles SET role='admin' WHERE id='AUTH_USER_UUID';

Important: Admin review access is now checked in the UI and enforced by RLS. The browser check is not the security boundary; the SQL policies are.
