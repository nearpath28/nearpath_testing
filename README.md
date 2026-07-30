# NearPath Tutors

A directory site for local tutors, coaches, and skill teachers — with real
accounts, real login, and real data for both parents/students and teachers.

## How it's structured

- `index.html` — the whole site: layout, styling, and app logic.
- `schema.sql` — the database structure to run once in Supabase.
- No other files. Teacher listings, student accounts, enrollments, and
  payments all live in your Supabase database, not in this repo.

The site is 100% static (just HTML/CSS/JS), so it can be hosted for free on
GitHub Pages. GitHub Pages can't run a server or a database itself — that's
what Supabase is for. Supabase gives you a hosted Postgres database plus a
login/signup system, and the site talks to it directly from the browser.

---

## Part 1 — Create your Supabase project

1. Go to **[supabase.com](https://supabase.com)** and sign up (free — GitHub
   login is the fastest option).
2. Click **New Project**. Pick any name and a database password (save that
   password somewhere — you likely won't need it again, but keep it).
   Choose the region closest to your users.
3. Wait ~2 minutes for the project to finish provisioning.

## Part 2 — Create the database tables

1. In your project, open the **SQL Editor** (left sidebar).
2. Click **New query**.
3. Open `schema.sql` from this folder, copy its entire contents, paste it
   into the editor, and click **Run**.
4. You should see "Success. No rows returned." That created 7 tables:
   `profiles`, `teacher_profiles`, `schedule_slots`, `enquiries`,
   `enrollments`, `payments`, `reviews` — plus security rules so users can
   only see and edit their own data, and a trigger that automatically
   recalculates a teacher's average rating whenever a review is added,
   edited, or removed.

### Already ran an older version of schema.sql?

If your project was set up before this update, run this once in the SQL
Editor to add what's new (the `reviews` table, the `maps_link` column, and
a fix so new teachers no longer show a fake 5-star rating) without losing
any existing data:

```sql
alter table teacher_profiles add column if not exists maps_link text default '';
alter table teacher_profiles alter column rating set default 0;
update teacher_profiles set rating = 0 where reviews = 0;
```

Then re-run the rest of `schema.sql` from the `-- 7) reviews` section
onward (the `create table reviews`, its RLS policies, and the trigger) —
those use `create table`/`create policy` without `if not exists`, so only
paste that portion if you haven't already created it.

If your project predates the automatic-distance feature (teachers used to
type in a distance note by hand), also run:

```sql
alter table teacher_profiles add column if not exists lat double precision;
alter table teacher_profiles add column if not exists lng double precision;
alter table teacher_profiles drop column if exists distance;
```

## Part 3 — Turn off email confirmation (recommended while testing)

By default Supabase requires users to click a confirmation link before they
can log in. That's good for production, but slows down testing.

1. Go to **Authentication → Providers → Email** (or **Authentication →
   Settings**, depending on the Supabase version).
2. Turn **off** "Confirm email".
3. Save.

You can turn this back on later before you launch for real — just know that
if it's on, new users must click a link in their email before their first
login works.

## Part 3.5 — Turn on code-based "Forgot password?"

The site has a **Forgot password?** link on the parent/student and teacher
login screens. A person enters their email, gets a 6-digit code, and enters
it (plus a new password) right there on the site — no email link to click,
so it works cleanly on a static GitHub Pages site with no redirect URL to
configure.

By default, Supabase's password-reset email only contains a link, not a
code, so this needs a one-time template edit:

1. In Supabase, go to **Authentication → Email Templates → Reset Password**.
2. Edit the template body so it displays `{{ .Token }}` — that's the
   6-digit code. For example, replace the body with something like:
   ```html
   <h2>Reset your password</h2>
   <p>Enter this code on the site to set a new password:</p>
   <p style="font-size:28px; font-weight:bold; letter-spacing:4px;">{{ .Token }}</p>
   <p>This code expires shortly, so use it soon.</p>
   ```
3. Save.

That's the only setup required — the site handles requesting the code,
verifying it, and setting the new password. If you skip this step, the
email people receive will still show a link instead of a code and the
"Forgot password?" flow won't have anything for them to type in.

## Part 4 — Connect the site to your project

1. In Supabase, go to **Project Settings → API**.
2. Copy the **Project URL** and the **anon public** key.
3. Open `index.html` in a text editor. Near the top, find:
   ```js
   const SUPABASE_URL = 'YOUR_SUPABASE_URL';
   const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
   ```
4. Replace both placeholder strings with the values you copied.

The anon key is not a secret — it's designed to sit in public frontend
code. What keeps your data safe is the row-level security policies in
`schema.sql`, which restrict who can read/write each row at the database
level, no matter who calls the API.

## Part 5 — Test it locally

Opening `index.html` by double-clicking it (`file://...`) will not work —
run a local server instead:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html`. Try:
- Registering as a teacher, filling in your profile (Teacher portal →
  Dashboard → Profile).
- Switching to the Parents portal, registering as a student, browsing
  teachers, enrolling, and sending an enquiry.
- Refreshing the page — you should stay logged in (Supabase keeps the
  session in the browser).

## Part 6 — Host it on GitHub Pages

1. Create a new GitHub repo (e.g. `nearpath-tutors`), public.
2. Upload `index.html` (with your real Supabase URL/key already filled in)
   and this `README.md`.
3. Go to **Settings → Pages**.
4. Under "Build and deployment": **Source: Deploy from a branch**, branch
   `main`, folder `/ (root)`. Save.
5. After a minute you'll get a URL like
   `https://<your-username>.github.io/nearpath-tutors/` — that's your live,
   working site.

## Part 7 — Set up the admin account

The site has an admin panel (click the 🛡️ icon in the top nav) for viewing
and removing any teacher or student profile. It's protected by a real
Supabase login, not just a password check in the page's JavaScript — so it
needs a one-time setup:

1. In Supabase, go to **Authentication → Users → Add user**.
   - Email: `admin@nearpathtutors.internal` (this must match exactly — it's
     the fixed email hardcoded into `index.html` as `ADMIN_EMAIL`, near the
     top of the file next to `SUPABASE_URL`. You can change it to any email
     you like in both places, as long as they match.)
   - Password: `yuvigothacked` (or whatever you'd prefer — this is the real
     password Supabase checks, so feel free to make it stronger).
   - Tick **Auto Confirm User** (or equivalent) so it doesn't need an email
     confirmation click.
2. Copy the new user's **UID** from the Users list.
3. In the **SQL Editor**, run (replacing `<uid>` with what you copied):
   ```sql
   insert into profiles (id, role, full_name) values ('<uid>', 'admin', 'Admin');
   ```
4. That's it. Go to the site, click the 🛡️ icon, and log in with username
   `admin` and the password you set in step 1.

If your project was set up before this feature existed, first run the new
migration block at the bottom of `schema.sql` (adds the `admin` role and
the delete permission it needs) — it's commented out by default, so paste
just that section into the SQL Editor and run it.

**Why a password field in the HTML isn't a real lock:** anyone can view the
source of a static site, so a password checked only in JavaScript could be
read straight out of the page and bypassed entirely — including the actual
delete calls, since the Supabase anon key is public by design (see Part 4).
To make deletion genuinely restricted to you, the admin login instead signs
in as a real Supabase account, and the database itself only allows deletes
from a signed-in user whose `profiles.role` is `'admin'` (see the
`is_admin()` policy in `schema.sql`). The username/password box is a
friendly front end for that; the actual security lives in Supabase and the
database, not in `index.html`.

## Part 8 — Deploy the "delete user" Edge Function

Removing someone from the admin panel used to only delete their `profiles`
row (and everything tied to it) — it left their actual login sitting in
Supabase's Auth system, unable to be used again on the site, but not
actually gone. This step makes "Remove" delete the login too.

This has to run on Supabase's servers, not in `index.html`, because it
needs the **service role key** — a secret that can bypass every security
rule in your database. That key must never be placed in frontend code
(unlike the anon key, which is safe to expose — see Part 4). A Supabase
Edge Function is a small piece of server-side code that keeps that key
private and only exposes one narrow action: "delete this one user, but
only if the person asking is a signed-in admin."

The function's code is in `supabase/functions/admin-delete-user/index.ts`
in this folder. It doesn't need `SUPABASE_URL`, the anon key, or the
service role key pasted into it — Supabase provides all three
automatically to every Edge Function.

**Easiest way — from the Supabase dashboard, no install needed:**

1. In your Supabase project, open **Edge Functions** in the left sidebar.
2. Click **Create a new function**, name it exactly `admin-delete-user`.
3. Delete the placeholder code it gives you, then open
   `supabase/functions/admin-delete-user/index.ts` from this folder, copy
   its entire contents, and paste them in.
4. Click **Deploy**.

**Alternative — Supabase CLI**, if you already have it installed:

```
supabase functions deploy admin-delete-user --project-ref <your-project-ref>
```

(Your project ref is the random string in your project's URL, e.g.
`abcdefghijklmnop` in `https://abcdefghijklmnop.supabase.co`.)

That's it — no other setup. Test it by removing a test account from the
admin panel, then checking **Authentication → Users** in Supabase to
confirm they're gone from there too, not just from the tables.

---

## What's real now, and what isn't

**Real, and persisted in your database:**
- Sign up / log in / log out for both parents and teachers, with sessions
  that survive a page refresh.
- Teacher profiles (subjects, fee, bio, schedule, Google Maps link) —
  editable by the teacher, visible to everyone.
- Students enrolling with a teacher.
- Enquiries sent from a student to a teacher.
- Fee status ("Mark as paid") and payment history.
- Written reviews — a parent can rate and leave a comment for a teacher
  from their dashboard; the teacher's average rating and review count
  update automatically everywhere it's shown. New teachers show "New"
  instead of a rating until their first review comes in.
- "Forgot password?" on the login screens — a person enters their email,
  gets a 6-digit code, and sets a new password right on the site (needs
  the one-time email template edit in Part 3.5).
- A Google Maps button — teachers paste a Maps share link into their
  profile editor, and it appears as a button on their public profile for
  students to tap.
- Automatic distance — teachers no longer type in a distance note by
  hand. Instead, a teacher taps "Use my current location" once in their
  profile editor to save their teaching spot's coordinates, and a
  parent/student taps "Use my location" while browsing. From then on,
  every teacher card and profile shows a live distance ("1.2 km away")
  calculated in the browser — no maps API key or paid geocoding service
  needed. Both sides can decline or skip this; the app falls back to
  showing the teacher's typed location text instead.
- An admin panel (🛡️ icon in the nav) — view every teacher and student
  profile and permanently remove one, including everything tied to it
  *and* their actual login in Supabase Auth (requires the Edge Function
  in Part 8 to be deployed — without it, removal deletes their data but
  leaves their login behind). Gated by a real Supabase login, not just a
  page-level password check — see Part 7.

**Still a placeholder, by design (per your last answer):**
- "Mark as paid" records that a payment happened — it does not move real
  money. Wiring up an actual payment gateway (e.g. Razorpay or Stripe) is a
  separate step for later, and needs a small server-side function (Supabase
  Edge Functions work well for this) since payment secrets can't live in
  frontend code.

**Not built yet, could be added later:**
- Fee reminder notifications (would need an email/SMS service).

Happy to build that out next, or anything else — just say the word.
