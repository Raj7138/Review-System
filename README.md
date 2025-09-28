# Review Website

An end-to-end web app where an admin posts business/campaign links and customers submit reviews with a Gmail address, rating, optional comment, UPI ID, and a screenshot (jpg/png). Uploads are visible only to the admin. Admin can track and mark payouts.

## Tech Stack (defaults)
- Next.js (App Router) + React + TypeScript
- Tailwind CSS for UI
- Prisma ORM
- SQLite (dev). For production, switch to PostgreSQL
- Local file storage for uploads in development. For production, use Cloudinary or S3 private bucket
- Simple admin auth via email/password stored in DB (hashed)

## Features
- Public landing page
- Customer submission page via campaign link `/r/[slug]`
- Enforce Gmail addresses (`@gmail.com`)
- Validate uploads: jpg/png only, max 5 MB
- Admin dashboard to: create campaigns, review submissions, view screenshots (private), mark payouts, export CSV

## Getting Started

1) Install dependencies
```
npm install
```

2) Set environment variables
- Copy `.env.example` to `.env.local` and fill values

3) Initialize the database
```
npx prisma migrate dev --name init
```

4) Run the dev server
```
npm run dev
```

Visit http://localhost:3000

## Environment Variables
See `.env.example` for full list. Key ones:
- `DATABASE_URL` (default points to local SQLite file)
- `ADMIN_DEFAULT_EMAIL`, `ADMIN_DEFAULT_PASSWORD` used to seed the first admin on first run
- `NEXTAUTH_SECRET` or `SESSION_PASSWORD` (we use a custom session with `iron-session`)

## Production Notes
- Use PostgreSQL and update `DATABASE_URL`
- Use Cloudinary or S3 for uploads. The current local storage saves to `uploads/` which is not suitable for serverless hosts
- Set secure cookies and enable HTTPS

## Scripts
- `npm run dev` – start dev server
- `npm run build` – production build
- `npm run start` – start production server
- `npm run lint` – lint code
- `npm run db:studio` – open Prisma Studio

## Directory Structure
```
app/
  admin/
    login/
      page.tsx
    page.tsx
  api/
    auth/
      login/route.ts
      logout/route.ts
    campaigns/
      route.ts
    reviews/
      route.ts
    uploads/
      [id]/route.ts
  r/
    [slug]/
      page.tsx
  globals.css
  layout.tsx
  page.tsx
components/
  Header.tsx
  Container.tsx
  Input.tsx
  Button.tsx
  Card.tsx
lib/
  prisma.ts
  session.ts
prisma/
  schema.prisma
uploads/ (created at runtime)
```

## Roadmap
- CSV export for payouts
- Email notifications
- Cloud storage integration (Cloudinary/S3)
- 2FA for admin
