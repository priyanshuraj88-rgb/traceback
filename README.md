# TraceBack: Lost and Found, RNS Institute of Technology

Report, search and manage lost and found items on campus.

## Put it online (about 30 minutes, free, no coding)

### 1. Database (Supabase)
1. Sign up at https://supabase.com and create a **New project** (region: Mumbai if offered). Wait until it is ready.
2. Open **SQL Editor**, paste everything from `supabase/setup.sql`, press **Run**. You should see "Success".
3. Paste `supabase/admin-password.sql`, type your password between the quotes after `pw text :=`, press **Run**.
4. Copy two values (from the **Connect** button or **Project Settings > API Keys**):
   - Project URL, like `https://abcd.supabase.co`
   - **Publishable** key (or the legacy **anon** key). Never use the *secret* or *service_role* key.

### 2. Code (GitHub)
1. Sign up at https://github.com, create a new repository named `traceback`.
2. Click **uploading an existing file**, then drag in everything **inside** the unzipped `traceback` folder
   (including the `src`, `public` and `supabase` folders). Press **Commit changes**.
   Use a laptop for this. `package.json` must be at the top level of the repository.

### 3. Website (Vercel)
1. Sign up at https://vercel.com using your GitHub account.
2. **Add New > Project**, import `traceback`. The framework should show **Vite**.
3. Add two **Environment Variables**:
   - `VITE_SUPABASE_URL` = your Project URL
   - `VITE_SUPABASE_KEY` = your publishable key
4. Press **Deploy**. You get a public link that works on any phone.

If you change a variable later, you must **Redeploy**.

### 4. Check it
Open the link on your phone. Report a found item with a photo. On another device press **This is mine**.
Back on your phone press **Manage**, enter the PIN and **Approve**. The other device sees your number under **My activity**.

## Run on your laptop (optional)
Install Node.js 22+, copy `.env.example` to `.env`, fill it in, then run `npm install` and `npm run dev`.

## Viva notes
**Stack:** React (Vite) and React Router for the interface; Supabase (PostgreSQL + file storage) as the backend; Vercel for hosting.

**Where things are**
| File | What it does |
|---|---|
| `src/App.jsx` | Header, routes, dark theme |
| `src/pages/Home.jsx` | Search and filters |
| `src/pages/Report.jsx` | Report form and photo upload |
| `src/pages/Item.jsx` | Item details, claim request, matches |
| `src/pages/Manage.jsx` | PIN, approve claims, edit, delete |
| `src/utils.js` | Matching logic |
| `src/api.js` | Talks to Supabase, shrinks photos |
| `supabase/setup.sql` | Tables and database functions |

**Likely questions**
- *How is data protected without login?* Row Level Security blocks direct table access. The website can only call
  database functions, which return no phone numbers or USNs to the public.
- *How is the PIN stored?* Hashed with bcrypt. Five wrong tries lock the report for 15 minutes.
- *How does matching work?* Opposite type (lost vs found), then points for same category (3), each shared word (2)
  and shared place word (1). Score 4 or more is shown. A found date before the lost date is ignored.
- *Why are filters in the URL?* So Back and sharing keep the same search.
- *Limitations?* USN and phone are not verified, "My activity" is per browser, a forgotten PIN cannot be recovered,
  and the list shows the latest 500 reports.
- *Future scope?* College email login, OTP check, notifications, image-based matching.

## Before your demo
Free Supabase projects pause after about a week without use. Open the site the day before.
To change the name or colours: `src/App.jsx`, `index.html`, and the top of `src/styles.css`.
