# Bihar Board Test Series

## Setup

1. Install dependencies (new ones added: jsonwebtoken, bcryptjs):
   ```
   npm install
   ```

2. Open `.env` and set:
   - `JWT_SECRET` (already auto-generated for you)
   - `ADMIN_USERNAME` and `ADMIN_PASSWORD` (change these from the defaults!)

3. Create the admin login (run once):
   ```
   npm run seed:admin
   ```

4. Start the server:
   ```
   npm start
   ```

5. Log in at `/login.html` with the username/password you set in `.env`.
   To change the password later, log in and use the "change password" API
   (`PUT /api/auth/change-password`), or edit `.env` and re-run the seed
   script after deleting the old admin user from MongoDB.

## What changed in this update

See the full changelog in the chat, but in short:
- Real admin login (JWT-based) replacing the old hardcoded client-side check
- admin.html now requires login - it can no longer be opened directly
- Fixed a critical bug: correct answers were being sent to students'
  browsers before they submitted a test. Scoring now happens server-side.
- Wired up auth, test, and result routes that existed as empty files
- Added input validation and duplicate checks across subjects/chapters/questions
- Centralized error handling, consistent API responses
- Fixed a bug where "random test" always returned every question instead
  of a random subset
- Unified the API base URL (was hardcoded to a specific domain in places)
- Removed stray/junk files left in the repo
- Refreshed the site-wide color palette and typography via a new theme.css

## New in this release: Student accounts, leaderboard, notes & notifications

- **Student login / sign up** - `/login.html` now has Student Login, Sign Up,
  and Admin tabs. Students get their own JWT session stored separately from
  the admin session, so both can be logged in on the same browser at once.
- **Student profile** - `/profile.html` shows the logged-in student's stats
  (tests taken, average %, best %, total points), recent results, and lets
  them edit their name/email/class/password.
- **Leaderboard** - `/leaderboard.html` ranks students by total points earned
  across every test/practice result they've completed, with a podium for the
  top 3. Guest (not-logged-in) attempts aren't ranked since there's no
  account to attribute them to.
- **Admin PDF upload** - the admin panel has a new "Upload Study Material"
  section to upload PDFs (notes) tagged by subject/chapter. Files are stored
  in `backend/uploads/` and served at `/uploads/<file>`. Students browse and
  download them from `/notes.html`.
- **Notifications** - a bell icon in the site navbar (shown on every student
  page) shows the latest updates: new questions added, new tests created,
  and new PDFs uploaded - so students always know what's fresh.
- New dependency: `multer` (PDF upload handling) - included in `package.json`,
  just run `npm install` again to pick it up.
- No `.env` changes needed - student accounts reuse the same `JWT_SECRET`.

