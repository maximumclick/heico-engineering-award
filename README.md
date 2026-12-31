# HEICO Engineering Awards

- `index.html` is the student page (questionnaire, subsidiary match, saves to the database).
- `challenges/index.html` is the Challenges page: how the award works. It has no entry form yet.
- `admin/index.html` is HEICO Engineering Awards Admin: sign in, see entries, open resumes, delete entries, export CSV.
- `sql/setup.sql` creates the database tables, the private resume storage and the access rules.
- `config.js` holds the Supabase project address and public (anon) key.
- `server/` is an older self-hosted alternative and is not used.

## Setup (free Supabase account)
1. Create a project at https://supabase.com.
2. SQL Editor > paste `sql/setup.sql` > Run.
3. Authentication > Users > Add user: create the admin account (email and password).
4. Authentication > Sign In / Providers: turn OFF "Allow new users to sign up" so only that admin can sign in.
5. Project Settings > API: copy the Project URL and the anon public key into `config.js`.
6. Commit. The student page is at the site root and the admin page is at /admin/.

Note: the AI match step only runs inside Claude. On this site the match uses the built-in scoring rule instead.
