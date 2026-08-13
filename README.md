# Artisan Roast — React + Tailwind CSS

This is a React (Vite) + Tailwind CSS v4 rebuild of the original static Bootstrap/HTML
"Artisan Roast" coffee shop site.

## What changed
- **Framework:** plain HTML pages -> React components with client-side routing (react-router-dom)
- **Styling:** Bootstrap 5 -> Tailwind CSS v4 utility classes, with a custom coffee color
  palette and Fraunces/Poppins fonts defined in src/index.css
- **Icons:** Font Awesome CDN -> lucide-react (UI icons) + react-icons/fa (brand icons)
- **Interactivity:** Bootstrap JS tabs/collapse -> React state (menu filters, gallery filters,
  mobile nav, login/register tabs, forms)
- **Content:** all copy, pricing, and images were carried over from the original site;
  order.html (a raw script fragment in the original) is now a proper /order page with a
  working cart built on React state

## Project structure
```
src/
  components/   Navbar, Footer, Layout, StarRating, AdminRoute
  context/      AuthContext.jsx - user session + admin role
  lib/          menuApi.js, galleryApi.js - Supabase CRUD calls
  data/         siteData.js - static content not yet in the database (reviews, hours, etc.)
  pages/        Home, Menu, Gallery, Reviews, Reservation, Contact, Login,
                ResetPassword, About, Order
  pages/admin/  AdminDashboard, AdminMenuItems, AdminGalleryItems
public/images/  all original images, unchanged
supabase/       schema.sql - run this in the Supabase SQL Editor once
```

## Getting started
```bash
npm install
npm run dev       # start the dev server
npm run build      # production build to dist/
npm run preview    # preview the production build
```

## Admin Dashboard (Menu + Gallery CRUD)
There's a protected `/admin` page where an admin can add, edit, and delete menu items and
gallery photos — changes show up immediately on the public `/menu` and `/gallery` pages, since
both now read from Supabase instead of hardcoded data.

1. **Run the schema once.** Open `supabase/schema.sql`, copy its contents, and run it in the
   Supabase Dashboard -> SQL Editor -> New query. This creates:
   - `profiles` (tracks who's an admin, auto-filled when someone registers)
   - `menu_items` and `gallery_items` (with Row Level Security: anyone can view, only admins
     can write)
   - seed rows so the site isn't empty on first load
2. **Register a normal account** on `/login` if you haven't already (this creates your
   `profiles` row).
3. **Make yourself admin.** In Supabase Dashboard -> Authentication -> Users, copy your user's
   UID, then run in the SQL Editor:
   ```sql
   update public.profiles set is_admin = true where id = 'PASTE-YOUR-UID-HERE';
   ```
4. **Log out and back in** (or just refresh) — an "Admin" link now appears in the navbar, next
   to your account. It opens `/admin`, which is only reachable by admins (anyone else is
   redirected away).

You can flag as many accounts as admin as you like by repeating step 3.

## Supabase Auth (Login page)
The `/login` page is wired up to Supabase Authentication (email/password) via
`src/supabase.js` and `src/context/AuthContext.jsx`. Credentials come from a `.env` file
(not committed to git) rather than being hardcoded.

1. In the [Supabase Dashboard](https://supabase.com/dashboard), create a project (or use an
   existing one).
2. Project Settings -> API -> copy the **Project URL** and the **anon / public key**.
3. Open the `.env` file in the project root and replace the placeholder values:
   ```
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-public-key
   ```
   (A blank template also lives in `.env.example` in case `.env` ever gets deleted — copy it to
   `.env` and fill it in the same way.)
4. Authentication -> Providers -> **Email** is enabled by default on new Supabase projects, so
   no extra setup is usually needed. (Optional: under Authentication -> Settings, you can turn
   off "Confirm email" for faster local testing — otherwise new accounts must click a
   confirmation link emailed to them before their first login.)
5. **Restart the dev server** (`Ctrl+C` then `npm run dev`) — Vite only reads `.env` on startup,
   so changes won't take effect with hot-reload alone.
6. Register a new account on `/login`, then log in — the navbar will show the signed-in user's
   name/email with a logout button.

If the login page shows a raw Supabase error message (e.g. about an invalid API key) or the
browser console shows a `[supabase]` warning, it means `.env` still has placeholder values.

### Forgot password
The login page has a "Forgot password?" link that emails a reset link, and `/reset-password`
is the page that link opens to let the user set a new password. For this to work outside of
`localhost`, add your site's URL to Supabase:

- Authentication -> URL Configuration -> **Redirect URLs** -> add your deployed URL's
  `/reset-password` path (e.g. `https://yourdomain.com/reset-password`).
- `http://localhost:5173/reset-password` is usually allowed automatically for local dev, but
  add it explicitly if the reset link ever fails to redirect back into the app.

`.env` is listed in `.gitignore` so your real keys never get committed — always share
`.env.example` (no real values) if you push this project to a repo.

## Notes
- Forms (contact, reservation, review) are still client-side only — wire them up to a real
  backend or Supabase table when ready.
- The `/order` page still uses the static menu list in `src/data/siteData.js` rather than the
  database — point it at `fetchMenuItems()` from `src/lib/menuApi.js` (same pattern as `/menu`)
  if you want ordering to reflect admin changes too.
- Contact details, social links, opening hours, and reviews still live in
  `src/data/siteData.js` — only menu items and gallery photos were moved into Supabase.
