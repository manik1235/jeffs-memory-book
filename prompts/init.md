Here's the updated prompt with Jeff's details filled in:

---

> **Project: Jeff's Memory Book — Memorial Website**
>
> Build a memorial website for Jeff Kolberg (June 24, 1990 – December 21, 2025). The GitHub repo is `jeffs-memory-book`. Use **Payload CMS 3.x** (which runs on Next.js 15 App Router), **Neon** (PostgreSQL), and **Cloudflare R2** for media storage. The site will be hosted on **Vercel**.
>
> ---
>
> **Content Collections**
>
> Create the following Payload collections:
>
> 1. **Photos**
>    - `image` (upload field, stored in Cloudflare R2)
>    - `caption` (textarea)
>    - `dateTaken` (date field, with a "year only" option)
>    - `peopleInPhoto` (array of text — just names for now, not a relation)
>    - `story` (rich text — a longer memory or context attached to this photo)
>    - `uploadedBy` (relation to Users)
>    - `status` (select: draft | published — defaults to draft so admin can approve)
>
> 2. **Memories**
>    - `title` (text)
>    - `body` (rich text)
>    - `author` (text — their name as they want it displayed)
>    - `submittedBy` (relation to Users, optional — public submissions won't have this)
>    - `status` (select: draft | published)
>
> 3. **Videos**
>    - `title` (text)
>    - `url` (text — YouTube or Vimeo embed URL)
>    - `description` (textarea)
>    - `status` (select: draft | published)
>
> 4. **Users** (extend Payload's built-in)
>    - Roles: `admin` and `editor`
>    - Editors can create and edit their own submissions but cannot publish — only admins can set status to published
>    - Admins have full access
>
> ---
>
> **Frontend Pages** (Next.js App Router)
>
> - `/` — Home page with a hero section showing Jeff's name, dates (June 24, 1990 – December 21, 2025), and a short placeholder bio paragraph. Below the hero, preview sections for recent photos and memories.
> - `/photos` — Masonry or grid gallery of all published photos, with a lightbox on click showing the full image, caption, story, people in the photo, and date.
> - `/memories` — List of all published written memories shown as cards, with author name and date submitted.
> - `/videos` — Grid of embedded videos.
> - `/remember` — A public submission form where anyone can submit a written memory. Fields: their name, their relationship to Jeff, and their memory (rich text or textarea). Submissions land as draft Memories in Payload for admin approval. Use a server action or API route — no external form service needed.
>
> ---
>
> **Auth & Access**
>
> - The Payload admin panel (`/admin`) is the editing interface for trusted family members
> - Seed one initial admin user on first run via a seed script
> - No public-facing login — `/remember` is open to all, editing is admin panel only
>
> ---
>
> **Environment Variables**
>
> Scaffold a `.env.example` with:
> - `DATABASE_URI` (Neon PostgreSQL connection string)
> - `PAYLOAD_SECRET`
> - `R2_ACCESS_KEY_ID`
> - `R2_SECRET_ACCESS_KEY`
> - `R2_BUCKET`
> - `R2_ENDPOINT`
> - `NEXT_PUBLIC_SITE_URL`
>
> ---
>
> **Design**
>
> - Clean, warm, minimal aesthetic — serif headings, soft off-white background, muted earth tones
> - The feeling of a well-loved family photo album, not a corporate website
> - Mobile friendly
> - No flashy animations — quiet and respectful
> - Use Tailwind CSS
>
> ---
>
> **Other notes**
>
> - Use `@payloadcms/db-postgres` for the database adapter
> - Use `@payloadcms/storage-s3` for R2 (it's S3-compatible)
> - Include a `README.md` with setup steps: cloning, env setup, Neon DB creation, R2 bucket creation, Vercel deployment
> - Do not use Payload Cloud — everything self-hosted on Vercel + Neon + R2

---

One thing worth adding once Claude Code gets the scaffold up: have it generate a simple **editor invite flow** — even just a script that creates a new editor account from the command line — so you can get family members set up without having to walk them through the Payload admin yourself.
