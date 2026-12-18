# PROJECT_PLAN.md — Tejas Sangvi Portfolio

> **For Claude Code:** This file is your main instruction set. Read it fully before writing any code. Work **one phase at a time** (Section 11), tick checkboxes in this file as you finish tasks, and stop at the end of each phase so the owner can test. The design system (Section 7) is binding. If a choice isn't covered here, ask before inventing one.

---

## Table of contents

1. Project overview and goals
2. Final tech stack with reasons
3. Folder and file structure
4. Database schema (Prisma)
5. API routes
6. Pages and components
7. Design system
8. Auth and security design
9. Media upload flow
10. SEO and sharing
11. Phased build plan (with checkboxes)
12. Acceptance criteria per phase
13. Testing checklist
14. Render deployment guide
15. Working rules for Claude Code
16. Future improvements
- Appendix A: `.env.example`
- Appendix B: Seed data (placeholders the owner must fill)

---

## 1. Project overview and goals

**What:** A personal portfolio site for **Tejas Sangvi** with a private admin panel. Both live in one Next.js app, deployed as a single Render Web Service.

**Primary audience:** Recruiters and hiring managers who open the link from a resume, LinkedIn, email or WhatsApp. They usually spend under 60 seconds on the site, often on a phone.

**Goals, in priority order:**

1. **Show who Tejas is in under 5 seconds.** Name, headline, short bio, and plain links (Resume, GitHub, LinkedIn, Email) sit above the fold on mobile.
2. **Prove ability through projects.** Each project has a case-study page: problem, approach, role, results, media, links.
3. **Look designed by a thoughtful human.** Editorial, typography-led, calm. No generic AI-template look (see Section 7).
4. **Be fast and reliable.** Lighthouse 95+ in all four categories. Good link previews on LinkedIn, WhatsApp and email.
5. **Let the owner edit everything without code.** `/admin` has full CRUD, media uploads and Markdown editing. Changes appear on the live site right away, with no redeploy.

**Non-goals for v1:** blog, analytics, multiple admins, comments, i18n, CMS plugins (see Section 16).

**Definition of done for the whole project:** All phases 0–7 are ticked, the site runs on Render at a public URL, every acceptance criterion in Section 12 passes, and no placeholder text (`[...]`) is visible on the live site.

---

## 2. Final tech stack with reasons

| Layer | Choice | Why |
|---|---|---|
| Framework | **Next.js (App Router), latest stable**, React Server Components | One app for public pages, admin UI and API routes, so it deploys as one Render service. Server components read the DB directly, so public pages ship very little JS. |
| Language | **TypeScript** (`strict: true`) | Typed models end to end (Prisma → Zod → UI). Fewer runtime bugs. |
| Styling | **Tailwind CSS v4** (CSS-first `@theme` tokens) | Tokens live in one place. Utility classes keep components small. If the installed version is v3, put the same tokens in `tailwind.config.ts`. |
| UI primitives | **shadcn/ui**, restyled | Accessible Radix primitives (Dialog, AlertDialog, DropdownMenu, Switch, Tabs, Select). Components are copied into the repo, so they're fully restyled to our tokens: no shadows, 6px radius, hairline borders. |
| Database | **PostgreSQL on Neon (free tier) + Prisma** | See decision note below. |
| Validation | **Zod** | One schema per entity in `lib/validation/`, shared by client forms and server handlers. |
| Forms | **react-hook-form** + `@hookform/resolvers/zod` | Small, fast, works with Zod. |
| Auth | **jose** (JWT HS256) + **bcryptjs** | `jose` works in every Next runtime (including middleware/proxy). `bcryptjs` is pure JS, so there are no native build problems on Render. |
| Media | **Cloudinary** (signed direct uploads) + YouTube/Vimeo embeds | Render's disk is ephemeral. Cloudinary stores and transforms images and short videos. Long videos are embedded. |
| Markdown | **react-markdown** + `remark-gfm` + `rehype-sanitize` | Safe by default (raw HTML disabled), and sanitized again on top. The same renderer is used for the admin preview and the public page. |
| Motion | **motion** (the package formerly called framer-motion) via `LazyMotion` + `domAnimation` | Only for page-enter fade and lightbox open/close. Hover effects use CSS. |
| Drag and drop | **@dnd-kit/core** + `@dnd-kit/sortable` | Accessible (keyboard reorder), small. |
| Toasts | **sonner** (shadcn's toast) | Restyled to match tokens. |
| Icons | **lucide-react** | One consistent, thin-stroke set. Used sparingly. |
| Theme | **next-themes** (class strategy, default = system) | Dark mode without a flash on load. |
| Email (optional) | **Resend** HTTP API | Notification on new contact message. Uses HTTP, not SMTP, which avoids possible SMTP port limits on Render's free tier. |
| Testing | **Vitest** (unit) + **Playwright** (smoke e2e) | Fast and simple. |
| Lint/format | ESLint (next config) + Prettier + `prettier-plugin-tailwindcss` | Consistent code. |
| Runtime | **Node 24 LTS** (or 22 LTS if Render or a dependency needs it) | Pinned in `package.json` `engines` and `.node-version`. |
| Hosting | **Render Web Service** (+ Neon + Cloudinary) | Matches owner's preference. GitHub auto-deploy. |

### Database decision: PostgreSQL (Neon) + Prisma, not MongoDB

- **The data is relational.** Projects own media, a project has a cover image, settings point to a photo/resume/OG image, and skills belong to categories. Foreign keys with `onDelete` rules stop dangling records. Mongo would push that into app code.
- **Prisma gives generated types and real migrations.** The schema in Section 4 is the single source of truth, and `prisma migrate` versions every change. That's easier for Claude Code to follow and safer for production data.
- **Postgres arrays** (`String[]`) cover tags, tech stack and bullets cleanly, with a GIN index for tag filtering.
- **Neon's free tier** is serverless Postgres with a pooled connection string. It scales to zero when idle, and waking it adds roughly a second to the first query. That's fine for a portfolio. Check Neon's current free-tier limits during Phase 0.
- **Don't use Render's free Postgres.** Render's free databases have historically expired after a fixed number of days. Confirm against Render's current docs.

### Prisma version note

Prisma 7+ moved the connection URL out of `schema.prisma` into `prisma.config.ts` and requires a driver adapter (`@prisma/adapter-pg`). **Check the installed major version's docs** and follow that setup. Use the **pooled** Neon URL at runtime (`DATABASE_URL`) and the **direct** URL for migrations (`DIRECT_URL`).

### Next.js version note

In Next.js 16+, `middleware.ts` was renamed to `proxy.ts`. Use whichever file name the installed version expects. This plan says "middleware/proxy" to mean that file. Caching APIs also changed between versions. For "changes show up immediately", this plan only uses `revalidatePath`, which works across versions (see Section 8.6).

---

## 3. Folder and file structure

```
portfolio/
├── PROJECT_PLAN.md
├── README.md
├── .env.example
├── .env.local                     # git-ignored
├── .gitignore
├── .node-version                  # "24"
├── .prettierrc
├── eslint.config.mjs
├── next.config.ts                 # images, security headers, redirects
├── postcss.config.mjs
├── prisma.config.ts               # if Prisma 7+
├── render.yaml                    # Render Blueprint
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
├── components.json                # shadcn config
├── middleware.ts | proxy.ts       # auth gate for /admin and /api/admin
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts                    # idempotent upserts from content/seed-data.ts
│
├── content/
│   └── seed-data.ts               # owner's info + placeholder projects (Appendix B)
│
├── scripts/
│   ├── hash-password.ts           # prints base64 bcrypt hash for ADMIN_PASSWORD_HASH
│   ├── check-placeholders.ts      # fails if "[" placeholders remain in published content
│   └── cleanup-orphans.ts         # lists/deletes Cloudinary assets with no DB row
│
├── public/
│   ├── favicon.ico
│   ├── icon.svg
│   └── fonts/                     # font files used by OG image generation only
│
├── src/
│   ├── app/
│   │   ├── layout.tsx             # fonts, ThemeProvider, base metadata
│   │   ├── globals.css            # Tailwind + @theme tokens + print styles
│   │   ├── not-found.tsx
│   │   ├── error.tsx
│   │   ├── robots.ts
│   │   ├── sitemap.ts
│   │   ├── opengraph-image.tsx    # default OG (uses SiteSettings OG image if set)
│   │   │
│   │   ├── (site)/                # public route group
│   │   │   ├── layout.tsx         # SiteHeader + SiteFooter, narrow column
│   │   │   ├── page.tsx           # Home: Intro, Selected work, Experience, Research, Achievements, Contact
│   │   │   ├── about/page.tsx     # Long bio, Education, Skills
│   │   │   ├── projects/
│   │   │   │   ├── page.tsx       # All projects + tag filter
│   │   │   │   └── [slug]/
│   │   │   │       ├── page.tsx
│   │   │   │       └── opengraph-image.tsx
│   │   │   └── resume/route.ts    # GET → 302 to current resume URL (stable link /resume)
│   │   │
│   │   ├── admin/
│   │   │   ├── login/page.tsx     # public (outside the auth gate)
│   │   │   └── (panel)/
│   │   │       ├── layout.tsx     # AdminSidebar + content area; calls requireAdmin()
│   │   │       ├── page.tsx       # Overview: counts, unread messages, quick links
│   │   │       ├── projects/
│   │   │       │   ├── page.tsx           # table + drag reorder
│   │   │       │   ├── new/page.tsx
│   │   │       │   └── [id]/page.tsx      # edit form + media manager
│   │   │       ├── experience/ (page.tsx, new/, [id]/)
│   │   │       ├── research/   (page.tsx, new/, [id]/)
│   │   │       ├── achievements/ (page.tsx, new/, [id]/)
│   │   │       ├── skills/page.tsx        # categories + skills inline editing
│   │   │       ├── education/ (page.tsx, new/, [id]/)
│   │   │       ├── links/page.tsx         # social links
│   │   │       ├── settings/page.tsx      # profile, photo, resume, SEO, OG image
│   │   │       └── messages/page.tsx      # inbox
│   │   │
│   │   └── api/
│   │       ├── health/route.ts
│   │       ├── contact/route.ts
│   │       ├── auth/
│   │       │   ├── login/route.ts
│   │       │   ├── logout/route.ts
│   │       │   └── me/route.ts
│   │       └── admin/
│   │           ├── projects/
│   │           │   ├── route.ts               # GET list, POST create
│   │           │   ├── reorder/route.ts       # PATCH
│   │           │   └── [id]/
│   │           │       ├── route.ts           # GET, PATCH, DELETE
│   │           │       └── cover/route.ts     # PUT { mediaId }
│   │           ├── experience/ (route.ts, reorder/route.ts, [id]/route.ts)
│   │           ├── publications/ (route.ts, reorder/route.ts, [id]/route.ts)
│   │           ├── achievements/ (route.ts, reorder/route.ts, [id]/route.ts)
│   │           ├── skill-categories/ (route.ts, reorder/route.ts, [id]/route.ts)
│   │           ├── skills/ (route.ts, [id]/route.ts)
│   │           ├── education/ (route.ts, reorder/route.ts, [id]/route.ts)
│   │           ├── social-links/ (route.ts, reorder/route.ts, [id]/route.ts)
│   │           ├── settings/route.ts          # GET, PUT
│   │           ├── media/
│   │           │   ├── sign/route.ts          # POST → Cloudinary signature
│   │           │   ├── route.ts               # POST record uploaded/embedded media
│   │           │   ├── reorder/route.ts       # PATCH (gallery order)
│   │           │   └── [id]/route.ts          # PATCH alt/caption, DELETE
│   │           └── messages/
│   │               ├── route.ts               # GET list
│   │               └── [id]/route.ts          # PATCH { read }, DELETE
│   │
│   ├── components/
│   │   ├── ui/                    # restyled shadcn primitives (button, input, textarea, label,
│   │   │                          #   select, switch, dialog, alert-dialog, tabs, table, sonner)
│   │   ├── site/
│   │   │   ├── site-header.tsx
│   │   │   ├── site-footer.tsx
│   │   │   ├── theme-toggle.tsx
│   │   │   ├── section.tsx                # <section> with h2 + hairline divider
│   │   │   ├── intro.tsx
│   │   │   ├── text-links.tsx             # Resume · GitHub · LinkedIn · Email
│   │   │   ├── project-card.tsx
│   │   │   ├── project-list.tsx
│   │   │   ├── tag-filter.tsx             # client
│   │   │   ├── tag.tsx
│   │   │   ├── experience-list.tsx
│   │   │   ├── experience-item.tsx
│   │   │   ├── publication-list.tsx
│   │   │   ├── achievement-list.tsx
│   │   │   ├── skills-list.tsx
│   │   │   ├── education-list.tsx
│   │   │   ├── contact-form.tsx           # client
│   │   │   ├── project-meta.tsx           # dates, role, team size, stack
│   │   │   ├── project-links.tsx          # Live demo ↗ · Code ↗
│   │   │   ├── highlights.tsx             # highlights + metrics
│   │   │   ├── gallery.tsx                # grid of framed images
│   │   │   ├── lightbox.tsx               # client, <dialog>-based
│   │   │   ├── video-player.tsx           # Cloudinary <video> or embed facade
│   │   │   ├── embed-facade.tsx           # click-to-load YouTube/Vimeo
│   │   │   ├── markdown.tsx               # safe renderer, shared with admin preview
│   │   │   ├── fade-in.tsx                # client, motion, respects reduced motion
│   │   │   └── json-ld.tsx
│   │   └── admin/
│   │       ├── admin-sidebar.tsx
│   │       ├── page-header.tsx            # title + primary action
│   │       ├── data-table.tsx             # simple typed table
│   │       ├── sortable-table.tsx         # dnd-kit wrapper
│   │       ├── status-badge.tsx           # Draft / Published
│   │       ├── confirm-delete.tsx         # AlertDialog wrapper
│   │       ├── markdown-editor.tsx        # textarea + Write/Preview tabs (+ split on wide screens)
│   │       ├── string-list-input.tsx      # bullets, tags, tech stack
│   │       ├── metrics-input.tsx          # label/value rows
│   │       ├── media-uploader.tsx         # signed direct upload with progress
│   │       ├── media-grid.tsx             # preview, alt, reorder, delete, set cover
│   │       ├── embed-url-input.tsx        # YouTube/Vimeo URL → validated media
│   │       ├── single-file-field.tsx      # photo / resume / OG image
│   │       ├── form-field.tsx             # label + control + error text
│   │       └── forms/
│   │           ├── project-form.tsx
│   │           ├── experience-form.tsx
│   │           ├── publication-form.tsx
│   │           ├── achievement-form.tsx
│   │           ├── education-form.tsx
│   │           ├── social-link-form.tsx
│   │           └── settings-form.tsx
│   │
│   ├── lib/
│   │   ├── db.ts                  # Prisma client singleton
│   │   ├── env.ts                 # Zod-validated env (server) — crash early if missing
│   │   ├── auth/
│   │   │   ├── session.ts         # sign/verify JWT, cookie helpers
│   │   │   ├── password.ts        # bcrypt compare (decodes base64 hash)
│   │   │   └── require-admin.ts   # throws 401 / redirects if no valid session
│   │   ├── security/
│   │   │   ├── rate-limit.ts      # Postgres-backed fixed window
│   │   │   ├── origin-check.ts    # same-origin check for mutating requests
│   │   │   └── hash-ip.ts         # sha256(ip + IP_HASH_SALT)
│   │   ├── cloudinary.ts          # server SDK config, sign, destroy
│   │   ├── image-loader.ts        # next/image custom loader for Cloudinary
│   │   ├── embeds.ts              # parse YouTube/Vimeo URLs → embed IDs
│   │   ├── email.ts               # Resend notification (no-op if no key)
│   │   ├── revalidate.ts          # revalidatePublic()
│   │   ├── api.ts                 # json helpers, error mapping, typed handler wrapper
│   │   ├── slug.ts
│   │   ├── dates.ts               # "Jan 2025 – Present"
│   │   ├── queries/               # read functions used by public pages
│   │   │   ├── settings.ts
│   │   │   ├── projects.ts
│   │   │   ├── experience.ts
│   │   │   ├── publications.ts
│   │   │   ├── achievements.ts
│   │   │   ├── skills.ts
│   │   │   ├── education.ts
│   │   │   └── social-links.ts
│   │   └── validation/            # Zod schemas (one file per entity) + shared primitives
│   │       ├── common.ts          # url, optionalUrl, slug, stringList, yearMonth
│   │       ├── project.ts
│   │       ├── experience.ts
│   │       ├── publication.ts
│   │       ├── achievement.ts
│   │       ├── skill.ts
│   │       ├── education.ts
│   │       ├── social-link.ts
│   │       ├── settings.ts
│   │       ├── media.ts
│   │       ├── message.ts
│   │       └── auth.ts
│   └── types/
│       └── index.ts               # shared DTO types inferred from Zod
│
└── tests/
    ├── unit/
    │   ├── validation.test.ts
    │   ├── slug.test.ts
    │   ├── embeds.test.ts
    │   ├── session.test.ts
    │   ├── rate-limit.test.ts
    │   └── markdown-sanitize.test.ts
    └── e2e/
        ├── public.spec.ts
        ├── admin-auth.spec.ts
        └── contact.spec.ts
```

**Rules:** components stay under ~150 lines. Split when bigger. Server components by default. Add `"use client"` only for interactivity (forms, filter, lightbox, theme toggle, dnd, uploader).

---

## 4. Database schema (Prisma)

Conventions:
- IDs are `cuid()` strings. Timestamps are `createdAt` / `updatedAt`.
- `sortOrder Int` drives manual ordering (lower comes first). New items get `max + 1`.
- Public queries **always** filter `status: PUBLISHED`.
- Required vs optional is shown by `?` in Prisma. The table under each model repeats it in plain words.

```prisma
generator client {
  provider = "prisma-client-js"   // or "prisma-client" with output path if Prisma 7+
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")   // move to prisma.config.ts if Prisma 7+
  directUrl = env("DIRECT_URL")
}

enum PublishStatus {
  DRAFT
  PUBLISHED
}

enum MediaKind {
  IMAGE
  VIDEO
  DOCUMENT          // resume PDF
}

enum MediaProvider {
  CLOUDINARY
  YOUTUBE
  VIMEO
}

enum MediaUsage {
  PROJECT_GALLERY
  PROJECT_VIDEO
  PROFILE_PHOTO
  RESUME
  OG_IMAGE
}

enum EmploymentType {
  INTERNSHIP
  FULL_TIME
  PART_TIME
  CONTRACT
  FREELANCE
  RESEARCH
}

enum PublicationStatus {
  PUBLISHED
  ACCEPTED
  UNDER_REVIEW
  PREPRINT
  IN_PROGRESS
}

enum SocialKind {
  GITHUB
  LINKEDIN
  EMAIL
  X
  SCHOLAR
  WEBSITE
  OTHER
}

model Project {
  id             String        @id @default(cuid())
  slug           String        @unique
  title          String
  summary        String                         // one line, ≤ 160 chars
  descriptionMd  String        @default("")     // Markdown: problem, approach, role, results
  tags           String[]                       // used by the tag filter
  techStack      String[]
  highlights     String[]                       // short bullets
  metrics        Json          @default("[]")   // [{ label: string, value: string }]
  role           String?
  teamSize       Int?
  startDate      DateTime?
  endDate        DateTime?                      // null + startDate = ongoing
  liveUrl        String?
  repoUrl        String?
  status         PublishStatus @default(DRAFT)
  featured       Boolean       @default(false)
  sortOrder      Int           @default(0)
  seoTitle       String?
  seoDescription String?
  publishedAt    DateTime?
  coverMediaId   String?       @unique
  cover          Media?        @relation("ProjectCover", fields: [coverMediaId], references: [id], onDelete: SetNull)
  media          Media[]       @relation("ProjectMedia")
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt

  @@index([status, featured, sortOrder])
  @@index([tags], type: Gin)
}

model Media {
  id         String        @id @default(cuid())
  kind       MediaKind
  provider   MediaProvider
  usage      MediaUsage
  url        String                          // secure delivery URL or canonical embed URL
  publicId   String?       @unique           // Cloudinary public_id (null for embeds)
  resourceType String?                       // Cloudinary: image | video | raw
  embedId    String?                         // YouTube/Vimeo video id
  width      Int?
  height     Int?
  bytes      Int?
  format     String?
  durationS  Float?
  posterUrl  String?                         // video poster
  alt        String        @default("")      // required before publishing images (validated)
  caption    String?
  sortOrder  Int           @default(0)
  projectId  String?
  project    Project?      @relation("ProjectMedia", fields: [projectId], references: [id], onDelete: Cascade)
  coverOf    Project?      @relation("ProjectCover")
  createdAt  DateTime      @default(now())

  @@index([projectId, usage, sortOrder])
  @@index([usage])
}

model Experience {
  id             String         @id @default(cuid())
  company        String
  companyUrl     String?
  role           String
  employmentType EmploymentType @default(INTERNSHIP)
  location       String?                       // "Noida, India" or "Remote"
  startDate      DateTime
  endDate        DateTime?                     // null = Present
  bullets        String[]                      // 3–5 achievement bullets (validated)
  techStack      String[]
  certificateUrl String?
  status         PublishStatus  @default(PUBLISHED)
  sortOrder      Int            @default(0)
  createdAt      DateTime       @default(now())
  updatedAt      DateTime       @updatedAt

  @@index([status, sortOrder])
}

model Publication {
  id        String            @id @default(cuid())
  title     String
  authors   String[]                          // in order; owner's name is bolded in UI
  venue     String?
  year      Int?
  pubStatus PublicationStatus @default(IN_PROGRESS)
  url       String?
  doi       String?
  pdfUrl    String?
  abstract  String?
  status    PublishStatus     @default(PUBLISHED)
  sortOrder Int               @default(0)
  createdAt DateTime          @default(now())
  updatedAt DateTime          @updatedAt

  @@index([status, sortOrder])
}

model Achievement {
  id          String        @id @default(cuid())
  title       String                          // "Winner — XYZ Hackathon"
  issuer      String?                         // organiser / event
  date        DateTime?
  description String?
  url         String?
  status      PublishStatus @default(PUBLISHED)
  sortOrder   Int           @default(0)
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt

  @@index([status, sortOrder])
}

model SkillCategory {
  id        String   @id @default(cuid())
  name      String   @unique                  // "Languages", "Frameworks", "ML", "Tools"
  sortOrder Int      @default(0)
  skills    Skill[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Skill {
  id         String        @id @default(cuid())
  name       String
  categoryId String
  category   SkillCategory @relation(fields: [categoryId], references: [id], onDelete: Cascade)
  sortOrder  Int           @default(0)

  @@unique([categoryId, name])
  @@index([categoryId, sortOrder])
}

model Education {
  id          String   @id @default(cuid())
  institution String
  degree      String                          // "B.Tech"
  field       String?                         // "Computer Science and Engineering"
  location    String?
  startYear   Int
  endYear     Int?                            // null = ongoing / expected shown separately
  grade       String?                         // optional, owner decides whether to show
  description String?
  sortOrder   Int      @default(0)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([sortOrder])
}

model SocialLink {
  id          String     @id @default(cuid())
  kind        SocialKind
  label       String                          // shown as text: "GitHub"
  url         String                          // mailto: allowed for EMAIL
  showInIntro Boolean    @default(true)
  sortOrder   Int        @default(0)
  createdAt   DateTime   @default(now())
  updatedAt   DateTime   @updatedAt

  @@index([sortOrder])
}

model SiteSettings {
  id             String   @id @default("singleton")
  fullName       String
  headline       String
  shortBio       String                       // 2–3 lines, plain text
  longBioMd      String   @default("")
  location       String?
  email          String                       // public contact email
  availability   String?                      // "Open to fresher SWE roles from mid-2027"
  photoMediaId   String?
  resumeMediaId  String?
  ogImageMediaId String?
  seoTitle       String
  seoDescription String
  notifyOnMessage Boolean @default(true)
  updatedAt      DateTime @updatedAt
}

model Message {
  id        String   @id @default(cuid())
  name      String
  email     String
  message   String
  ipHash    String?                           // sha256(ip + salt), never the raw IP
  userAgent String?
  read      Boolean  @default(false)
  createdAt DateTime @default(now())

  @@index([read, createdAt])
}

model RateLimit {
  key         String   @id                    // e.g. "login:<ipHash>" or "contact:<ipHash>"
  count       Int      @default(0)
  windowStart DateTime @default(now())
}
```

### Field rules enforced by Zod (server and client)

| Entity | Rule |
|---|---|
| Project | `slug`: lowercase kebab-case, 3–80 chars, unique. Auto-generated from title, editable. `summary` ≤ 160. `metrics` items `{label ≤ 40, value ≤ 20}`, max 6. `highlights` max 6, each ≤ 140. `teamSize` 1–50. URLs must be `https://`. Publishing requires a cover image with alt text. |
| Media | Image `alt` required (1–160 chars) before the parent project can be published. Embed URL must parse to a YouTube or Vimeo ID. |
| Experience | `bullets` 1–6 entries (3–5 recommended, warning shown outside that range), each ≤ 200. `endDate` ≥ `startDate`. |
| Publication | `authors` ≥ 1. `year` 1990–2100. |
| SiteSettings | `shortBio` ≤ 320 chars. `seoTitle` ≤ 60. `seoDescription` ≤ 160. |
| Message | `name` 1–100, `email` valid, `message` 10–5000. Honeypot `company` must be empty. |
| SocialLink | `url` is https, or `mailto:` when `kind = EMAIL`. |

---

## 5. API routes

**Notes**
- Public pages read data **directly in server components** through `lib/queries/*`. No public GET API is needed except health.
- All `/api/admin/*` routes need a valid admin session. They're checked **twice**: in middleware/proxy, and again inside each handler with `requireAdmin()`. Never rely on middleware alone.
- All mutating routes (`POST/PUT/PATCH/DELETE`) also pass `originCheck()` (the `Origin` header must equal `SITE_URL`).
- Response envelope: success → `{ data: T }`, error → `{ error: { code: string, message: string, fields?: Record<string,string> } }`.
- Status codes: 200 OK, 201 Created, 204 No Content, 400 validation, 401 unauthenticated, 403 origin check failed, 404 not found, 409 conflict (slug), 429 rate-limited, 500 unknown.
- Every successful write calls `revalidatePublic()`.

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/health` | No | `?deep=1` optional | `{ status: "ok", time }`. With `deep=1` it adds `db: "ok"\|"error"` |
| POST | `/api/contact` | No (rate-limited 5 per 10 min per IP) | `{ name, email, message, company: "" , ts }` | `201 { data: { ok: true } }` |
| POST | `/api/auth/login` | No (rate-limited 5 per 15 min per IP) | `{ email, password }` | `200 { data: { ok: true } }` + sets cookie. 401 generic "Invalid credentials" |
| POST | `/api/auth/logout` | Yes | — | `204`, clears cookie |
| GET | `/api/auth/me` | Yes | — | `{ data: { email } }` |
| GET | `/api/admin/projects` | Yes | `?status=` optional | `{ data: ProjectListItem[] }` |
| POST | `/api/admin/projects` | Yes | `ProjectInput` | `201 { data: Project }` |
| GET | `/api/admin/projects/[id]` | Yes | — | `{ data: Project & { media: Media[] } }` |
| PATCH | `/api/admin/projects/[id]` | Yes | `Partial<ProjectInput>` | `{ data: Project }` |
| DELETE | `/api/admin/projects/[id]` | Yes | — | `204` (also deletes its Cloudinary assets) |
| PATCH | `/api/admin/projects/reorder` | Yes | `{ ids: string[] }` (new order) | `204` |
| PUT | `/api/admin/projects/[id]/cover` | Yes | `{ mediaId: string }` | `{ data: Project }` |
| GET / POST | `/api/admin/experience` | Yes | — / `ExperienceInput` | list / `201` item |
| GET / PATCH / DELETE | `/api/admin/experience/[id]` | Yes | — / partial / — | item / item / `204` |
| PATCH | `/api/admin/experience/reorder` | Yes | `{ ids }` | `204` |
| GET / POST | `/api/admin/publications` | Yes | — / `PublicationInput` | list / `201` |
| GET / PATCH / DELETE | `/api/admin/publications/[id]` | Yes | | |
| PATCH | `/api/admin/publications/reorder` | Yes | `{ ids }` | `204` |
| GET / POST | `/api/admin/achievements` | Yes | — / `AchievementInput` | list / `201` |
| GET / PATCH / DELETE | `/api/admin/achievements/[id]` | Yes | | |
| PATCH | `/api/admin/achievements/reorder` | Yes | `{ ids }` | `204` |
| GET / POST | `/api/admin/skill-categories` | Yes | — / `{ name }` | list incl. skills / `201` |
| PATCH / DELETE | `/api/admin/skill-categories/[id]` | Yes | `{ name }` / — | item / `204` (cascades skills) |
| PATCH | `/api/admin/skill-categories/reorder` | Yes | `{ ids }` | `204` |
| POST | `/api/admin/skills` | Yes | `{ name, categoryId }` | `201` |
| PATCH / DELETE | `/api/admin/skills/[id]` | Yes | `{ name?, categoryId?, sortOrder? }` / — | item / `204` |
| GET / POST | `/api/admin/education` | Yes | — / `EducationInput` | list / `201` |
| GET / PATCH / DELETE | `/api/admin/education/[id]` | Yes | | |
| PATCH | `/api/admin/education/reorder` | Yes | `{ ids }` | `204` |
| GET / POST | `/api/admin/social-links` | Yes | — / `SocialLinkInput` | list / `201` |
| PATCH / DELETE | `/api/admin/social-links/[id]` | Yes | | |
| PATCH | `/api/admin/social-links/reorder` | Yes | `{ ids }` | `204` |
| GET | `/api/admin/settings` | Yes | — | `{ data: SiteSettings & { photo, resume, ogImage } }` |
| PUT | `/api/admin/settings` | Yes | `SettingsInput` (incl. `photoMediaId`, `resumeMediaId`, `ogImageMediaId`) | `{ data: SiteSettings }` |
| POST | `/api/admin/media/sign` | Yes | `{ usage, resourceType: "image"\|"video"\|"raw", projectId? }` | `{ data: { cloudName, apiKey, timestamp, signature, folder, publicId? , uploadPreset? } }` |
| POST | `/api/admin/media` | Yes | Cloudinary result `{ publicId, secureUrl, resourceType, width, height, bytes, format, duration?, usage, projectId? }` **or** embed `{ embedUrl, usage: "PROJECT_VIDEO", projectId }` | `201 { data: Media }` |
| PATCH | `/api/admin/media/[id]` | Yes | `{ alt?, caption? }` | `{ data: Media }` |
| PATCH | `/api/admin/media/reorder` | Yes | `{ projectId, ids }` | `204` |
| DELETE | `/api/admin/media/[id]` | Yes | — | `204` (destroys on Cloudinary, unsets cover/settings refs) |
| GET | `/api/admin/messages` | Yes | `?filter=unread\|all` | `{ data: Message[], meta: { unread } }` |
| PATCH | `/api/admin/messages/[id]` | Yes | `{ read: boolean }` | `{ data: Message }` |
| DELETE | `/api/admin/messages/[id]` | Yes | — | `204` |
| GET | `/resume` | No | — | `302` to current resume URL, or `404` if none |

---

## 6. Pages and components

### 6.1 Public site

| Route | Contents | Rendering |
|---|---|---|
| `/` | **Intro** (name, headline, short bio, optional photo, text links). **Selected work** (featured + published projects, max 4, link "All projects →"). **Experience** (list). **Research** (hidden if empty). **Achievements** (hidden if empty). **Contact** (`#contact`, form + email address in text). | Static, revalidated on admin write |
| `/about` | Long bio (Markdown), Education, Skills by category (plain comma-separated lists), link to Resume. | Static, revalidated |
| `/projects` | All published projects: featured first, then `sortOrder`. Tag filter (client, `?tag=` in URL). | Static, client-side filter |
| `/projects/[slug]` | Title, summary, meta row (dates · role · team size), links (Live demo ↗, Code ↗), cover, Markdown case study, Highlights + Metrics, Gallery (lightbox), Video, Tech stack, prev/next project. | `generateStaticParams` + revalidation. 404 for drafts |
| `/resume` | Redirect to the PDF | Dynamic route handler |
| `/not-found` | Plain "Page not found" + link home | — |

**Header:** name (links home) on the left. On the right, text nav: `Work`, `About`, `Contact`, `Resume`. No hamburger icon: on mobile the four words fit on one line at 14px. If they don't, wrap to a second line under the name.

**Footer:** `© {year} Tejas Sangvi`, a small theme control (`System / Light / Dark` as text buttons), and a "Last updated {date}" line built from the latest `updatedAt`.

### 6.2 Admin panel

| Route | Contents |
|---|---|
| `/admin/login` | Email + password, a single button, a generic error line. No "forgot password" (reset happens by changing the env var). |
| `/admin` | Overview: counts per section, unread messages count with link, "View site ↗". |
| `/admin/projects` | Table: drag handle · Title · Status · Featured · Updated · actions (Edit, View ↗, Delete). Filter by status. "New project" button. |
| `/admin/projects/new`, `/[id]` | Two-column form on wide screens (fields left, media right). Single column on narrow screens. Sections: Basics (title, slug, summary, tags, tech), Case study (Markdown editor), Details (role, team, dates, links), Highlights & metrics, Media (gallery upload, cover choice, video upload or embed URL), SEO, Publish (status, featured). Sticky footer bar: `Save` (primary), `Cancel`, unsaved-changes indicator. |
| `/admin/experience` (+ new/edit) | Sortable table + form (bullets via `StringListInput`). |
| `/admin/research` (+ new/edit) | Table + form. |
| `/admin/achievements` (+ new/edit) | Table + form. |
| `/admin/skills` | Categories as stacked sections. Each has an inline list of skills: add with Enter, remove with ×, drag to reorder categories. |
| `/admin/education` (+ new/edit) | Table + form. |
| `/admin/links` | Sortable table with inline edit dialog. |
| `/admin/settings` | Profile (name, headline, short bio with character counter, long bio Markdown, location, email, availability), Photo, Resume PDF (upload replaces the old one, shows current file name + size + "Open ↗"), SEO (title/description with counters), OG image, Notifications toggle. |
| `/admin/messages` | Inbox table: unread rows in medium weight, plus Name · Email · first line · Received. Click a row to open a side panel with the full message and actions: Mark read/unread, Reply (mailto link), Delete. |

**Shared admin behaviors**
- Delete always opens an AlertDialog: "Delete '{title}'? This can't be undone." Buttons: Cancel / Delete. For projects, also say "Its images and videos will be deleted from Cloudinary."
- Toasts for every save/delete/error. Bottom-right, no icons except a small check/alert.
- Client validation with Zod. Server errors map back to fields.
- Unsaved changes: warn on navigation (`beforeunload` + an in-app confirm).
- Keyboard: `⌘/Ctrl + S` saves the current form.

---

## 7. Design system

> This section is **binding**. If a UI choice isn't covered here, choose the plainer option, or ask.

### 7.1 Principles

1. **Content first.** Typography and whitespace do the work. Decoration is the exception and needs a reason.
2. **One column.** Text measure is ~680–720px. Only galleries and the projects grid may widen (up to 1040px).
3. **Quiet hierarchy.** Size and spacing create hierarchy before weight or color does.
4. **One accent.** It's only for links (on hover or underline), focus rings and the active nav item. Never for backgrounds or big areas.
5. **Hairlines, not shadows.** 1px borders and dividers. Shadows are basically never used.
6. **Motion is a whisper.** 150–250ms, opacity and ≤ 4px translate. Disabled under `prefers-reduced-motion`.

### 7.2 Color tokens

All pairs below meet WCAG AA for their intended use (contrast ratios given against the matching background).

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#FAFAF9` | `#161514` | Page background |
| `--surface` | `#FFFFFF` | `#1D1C1A` | Cards, inputs, admin panels |
| `--surface-muted` | `#F3F2EF` | `#232220` | Table header, code blocks, tag background |
| `--fg` | `#1C1C1C` (≈16:1) | `#ECEAE6` (≈15:1) | Primary text |
| `--fg-muted` | `#6B6966` (≈5.2:1) | `#A3A09A` (≈6.9:1) | Secondary text, meta, dates |
| `--border` | `#E7E5E1` | `#2A2826` | Hairlines, card borders, dividers |
| `--border-strong` | `#D6D3CE` | `#3A3835` | Input borders, hover borders |
| `--accent` | `#2F5D50` (≈7.2:1) | `#8FB8A8` (≈8.3:1) | Links, focus ring, active nav |
| `--accent-fg` | `#FFFFFF` | `#161514` | Text on accent (primary button only) |
| `--danger` | `#A23B2C` | `#E08A7B` | Destructive actions, error text |
| `--success` | `#3F6B3A` | `#9BC29A` | Success toast text |

Rules:
- Never use pure `#000` or `#FFF` for page background or text in dark mode.
- No gradients anywhere. No opacity-blended colored backgrounds over large areas.
- Tags use `--surface-muted` + `--fg-muted`, not the accent.
- Selection color: `--accent` at 20% opacity.

### 7.3 Typography

- **Sans (body and UI):** `Geist Sans` via `next/font` (fallback `ui-sans-serif, system-ui`).
- **Serif (optional, headings h1/h2 on public site only):** `Newsreader` via `next/font`, weight 400–500. Controlled by one CSS variable (`--font-heading`), so switching back to sans everywhere is a single-line change.
- **Mono (small details: tags, dates in tables, code):** `Geist Mono`.
- Admin uses sans only.

**Type scale (rem, base 16px):**

| Token | Size / line-height | Weight | Use |
|---|---|---|---|
| `text-xs` | 0.8125rem (13px) / 1.5 | 400 | Tags, captions, footer |
| `text-sm` | 0.875rem (14px) / 1.55 | 400 | Meta, nav, table cells, labels |
| `text-base` | 1rem (16px) / 1.65 | 400 | UI text, admin body |
| `text-body` | 1.0625rem (17px) / 1.7 | 400 | Public prose (bio, case studies) |
| `text-lg` | 1.25rem (20px) / 1.5 | 500 | h3, card titles |
| `text-xl` | 1.5rem (24px) / 1.35 | 500 | h2 section titles |
| `text-2xl` | 1.875rem (30px) / 1.25 | 500 | h1 project title |
| `text-3xl` | 2.25rem (36px) / 1.15 | 500 | Name in Intro (desktop). Mobile uses `text-2xl` |

Rules:
- Only two weights: 400 and 500 (600 allowed for admin table headers). No bold-everything.
- Letter-spacing: `-0.01em` on ≥ `text-xl`, normal elsewhere. No all-caps labels except tiny admin table headers (`text-xs`, `tracking-wide`, `--fg-muted`).
- Max measure for prose: `65ch`.
- Links in prose: `--fg` with a 1px underline in `--border-strong`, offset 3px. On hover the underline and text turn `--accent`. Nav links: no underline, `--fg-muted` → `--fg` on hover, active item `--fg` + 1px accent underline.

### 7.4 Spacing, radius, borders, elevation

- **Spacing scale (4px base):** `1`=4, `2`=8, `3`=12, `4`=16, `6`=24, `8`=32, `12`=48, `16`=64, `24`=96. Use only these steps.
- **Layout rhythm:** page top padding 64 (mobile 40). Between home sections 96 (mobile 64). Section title → content 24. Between list items 32.
- **Content widths:** `--w-prose: 720px`, `--w-wide: 1040px`, page side padding 24 (mobile 20).
- **Radius:** `--radius-sm: 4px` (tags, inputs inside tables), `--radius: 6px` (buttons, inputs, cards), `--radius-lg: 8px` (images, dialogs). Nothing rounder. No pills except tags (still 4px).
- **Borders:** `1px solid var(--border)`. Hover: `--border-strong`.
- **Elevation:** none on the public site. Dialogs and popovers in admin may use `0 1px 2px rgb(0 0 0 / 0.04)`, which is barely visible, plus the border.

### 7.5 Motion

| Use | Spec |
|---|---|
| Page content enter | opacity 0 → 1, translateY 4px → 0, 200ms, `cubic-bezier(0.2, 0, 0, 1)`, once per navigation |
| Link/nav hover | color 150ms |
| Card hover | border-color 150ms. Image scale **not allowed** |
| Lightbox | backdrop opacity 200ms, image opacity + scale 0.98 → 1, 200ms |
| Toast | slide 8px + fade, 200ms |
| Reduced motion | every animation disabled (instant), with `@media (prefers-reduced-motion: reduce)` and motion's `useReducedMotion` |

No scroll-triggered reveals on every section. No staggered list animations.

### 7.6 Component styles

**Button**
- Primary: bg `--fg`, text `--bg`, radius 6, height 36 (admin) / 40 (public form), padding-x 16, `text-sm` 500. Hover: bg 90% `--fg`. Used once per view at most.
- Secondary: bg `--surface`, 1px `--border-strong`, text `--fg`. Hover: bg `--surface-muted`.
- Ghost: no border, text `--fg-muted`, hover text `--fg` + bg `--surface-muted`.
- Destructive: text `--danger`, 1px border `--border-strong`. On a confirm dialog: bg `--danger`, text white.
- Focus (all): `outline: 2px solid var(--accent); outline-offset: 2px`.
- Disabled: 50% opacity, `cursor: not-allowed`.
- Icons in buttons: Lucide 16px, stroke 1.5, only where they add meaning (upload, external link ↗, drag handle).

**Link**
- See typography. External links show a small `↗` (text glyph or Lucide `ArrowUpRight` 14px) after the label. Intro links are plain text separated by ` · ` in `--fg-muted`.

**Card (project)**
- 1px border, radius 8, bg `--surface`, no shadow. Thumbnail on top in a 16:10 frame (`object-cover`, radius 8 on top corners only, 1px bottom border). Body padding 16: title `text-lg`, summary `text-sm --fg-muted` (2 lines max), tags row.
- Whole card is one link (title is the accessible name). Hover: border `--border-strong`, title underline.
- Grid: 1 column under 640px, 2 columns ≥ 640px, inside `--w-wide`.
- A list variant (no thumbnail, title + summary + year on the right) is used on Home "Selected work" if there are fewer than 2 thumbnails.

**Tag**
- `text-xs`, Geist Mono, bg `--surface-muted`, text `--fg-muted`, padding 2×8, radius 4. In the filter: a button with `aria-pressed`. When selected: 1px `--fg` border, text `--fg`. Plus an "All" option.

**Input / Textarea / Select**
- Height 36 (admin) / 40 (public). bg `--surface`, 1px `--border-strong`, radius 6, padding-x 12, `text-sm`/`text-base`.
- Focus: border `--accent` + 2px focus ring (`--accent` at 25%).
- Error: border `--danger`, message below in `text-xs --danger`, linked via `aria-describedby`.
- Labels above fields, `text-sm` 500. Helper text `text-xs --fg-muted`. Character counters right-aligned.

**Table (admin)**
- Full width, `text-sm`. Header row bg `--surface-muted`, `text-xs` uppercase tracking-wide `--fg-muted`, 500/600 weight. Rows 44px high, 1px bottom border `--border`, hover bg `--surface-muted`. No zebra stripes. Actions sit right-aligned as ghost buttons, or in a `⋯` menu when there are more than two.

**Status badge:** text only with a 6px dot: Draft = `--fg-muted` dot, Published = `--success` dot. No filled colored pills.

**Dialog / AlertDialog:** radius 8, 1px border, bg `--surface`, max-width 440, padding 24, backdrop `rgb(0 0 0 / 0.4)` (no blur).

**Images and media frames:** consistent ratios: cover 16:10, gallery thumbnails 4:3 (object-cover), lightbox shows the original ratio. 1px `--border` around every screenshot, radius 8, bg `--surface-muted` while loading (no shimmer animation).

### 7.7 Wireframes (text)

**Home (desktop, 720px column)**

```
┌──────────────────────────────────────────────────────────────┐
│ Tejas Sangvi                         Work  About  Contact  Resume │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  [photo 72px, optional, radius 8]                            │
│  Tejas Sangvi                                    (text-3xl)  │
│  Software Engineer — Full-Stack & ML             (text-lg muted)
│                                                              │
│  Two to three lines of bio in body size. Plain, specific,    │
│  no buzzwords. Open to fresher SWE roles from 2027.          │
│                                                              │
│  Resume · GitHub ↗ · LinkedIn ↗ · Email                      │
│                                                              │
│  ──────────────────────────────────────────── (hairline)     │
│  Selected work                                  All projects →│
│  ┌───────────────┐  ┌───────────────┐    (grid may widen     │
│  │ [16:10 image] │  │ [16:10 image] │     to 1040px)         │
│  │ Title         │  │ Title         │                        │
│  │ One-line sum… │  │ One-line sum… │                        │
│  │ [Next.js][ML] │  │ [Python]      │                        │
│  └───────────────┘  └───────────────┘                        │
│                                                              │
│  ────────────────────────────────────────────                │
│  Experience                                                  │
│  Role, Company ↗                          Jun 2025 – Aug 2025│
│  Location · Internship                                       │
│  • Achievement bullet with a number                          │
│  • Achievement bullet                                        │
│  Python · FastAPI · PostgreSQL            Certificate ↗      │
│                                                              │
│  ────────────────────────────────────────────                │
│  Research              (hidden when empty)                   │
│  Paper title ↗                                               │
│  A. Author, **Tejas Sangvi**, B. Author — Venue, 2026        │
│  Under review                                                │
│                                                              │
│  ────────────────────────────────────────────                │
│  Achievements          (hidden when empty)                   │
│  Winner — Hackathon name                          Mar 2026   │
│                                                              │
│  ────────────────────────────────────────────                │
│  Contact                                                     │
│  Email me at name@example.com, or use the form.              │
│  Name [______________]   Email [______________]              │
│  Message [__________________________________]                │
│  [ Send message ]                                            │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│ © 2026 Tejas Sangvi        Theme: System · Light · Dark      │
└──────────────────────────────────────────────────────────────┘
```

**Project page**

```
← All projects

Project Title                                       (text-2xl, serif optional)
One-line summary in muted text.
2025 – 2026 · Role: Backend lead · Team of 4
Live demo ↗ · Code ↗

┌──────────────────────────────────────────────┐   (cover, 16:10, up to 1040px)
│                 [cover image]                │
└──────────────────────────────────────────────┘

Problem                                              (h2 from Markdown)
Body paragraphs at 17px / 1.7 …
Approach
…
My role
…
Results
…

Highlights                     Metrics
• Highlight one                 40%   faster cold start
• Highlight two                 1.2k  monthly users

Gallery                                              (grid 3 cols ≥ 768px, 2 cols mobile)
[4:3] [4:3] [4:3]
[4:3] [4:3]
→ click opens lightbox: image, caption, "3 / 5", ← → Esc, close button

Video
[poster frame with ▶ "Play video" — loads YouTube/Vimeo only on click]

Tech stack
Next.js · TypeScript · PostgreSQL · Docker

──────────────────────────────────────────────
← Previous project title          Next project title →
```

**Admin (projects list)**

```
┌───────────────┬──────────────────────────────────────────────────────┐
│ Tejas — Admin │  Projects                              [ New project ] │
│               │  All · Published · Draft                              │
│ Overview      │ ┌────┬──────────────────┬───────────┬────────┬───────┐ │
│ Projects  ◂   │ │ ⋮⋮ │ TITLE            │ STATUS    │FEATURED│UPDATED│ │
│ Experience    │ ├────┼──────────────────┼───────────┼────────┼───────┤ │
│ Research      │ │ ⋮⋮ │ Project One      │ • Published│  Yes  │ 2d ago│ Edit ⋯
│ Achievements  │ │ ⋮⋮ │ Project Two      │ • Draft    │  No   │ 5d ago│ Edit ⋯
│ Skills        │ └────┴──────────────────┴───────────┴────────┴───────┘ │
│ Education     │                                                       │
│ Links         │                                                       │
│ Settings      │                                                       │
│ Messages (2)  │                                                       │
│               │                                                       │
│ View site ↗   │                                                       │
│ Log out       │                                                       │
└───────────────┴──────────────────────────────────────────────────────┘
Sidebar: 224px, bg --surface, 1px right border, text-sm items, active = --fg + 2px accent left bar.
Mobile (< 768px): sidebar collapses into a top bar with a section <select>.
```

**Admin (project edit, wide screens)**

```
Projects / Edit "Project One"                         View ↗
┌───────────────────────────────────┬──────────────────────────┐
│ Basics                            │ Cover & gallery          │
│ Title [__________]                │ [drop zone: Upload images]│
│ Slug  [project-one]  (auto)       │ [img][img][img]  drag ⋮⋮  │
│ Summary [____] 84/160             │  ★ Cover · Alt · Delete   │
│ Tags [Next.js ×][ML ×][+]         │                          │
│ Tech [ ... ]                      │ Video                    │
│                                   │ ( ) Upload  (•) Embed URL│
│ Case study                        │ [https://youtu.be/...]   │
│ [Write | Preview]                 │                          │
│ ┌───────────────────────────────┐ │ Publish                  │
│ │ ## Problem ...                │ │ Status  (Draft ▾)        │
│ └───────────────────────────────┘ │ Featured [toggle]        │
│ Details · Highlights · Metrics ·  │                          │
│ SEO                               │                          │
├───────────────────────────────────┴──────────────────────────┤
│ Unsaved changes                              Cancel  [ Save ] │
└──────────────────────────────────────────────────────────────┘
```

### 7.8 Do / Don't (enforced)

**Do**
- Minimal, editorial, typography-led layout. Lots of whitespace. A single narrow column (680–760px for text). Wider only for galleries and the project grid.
- Neutral palette from 7.2, one accent used only for links and focus. Dark mode is warm near-black, never pure black, never neon.
- One sans family (Geist), optional serif for public h1/h2 only, a clear type scale, body line-height 1.6–1.7, weight changes used sparingly.
- 1px hairlines instead of shadows. Radius 4–8px. 4/8px spacing scale.
- Minimal, purposeful motion (150–250ms) that respects `prefers-reduced-motion`.
- Real project screenshots in clean, consistent frames.
- WCAG AA contrast, visible focus states, semantic HTML (`header`, `nav`, `main`, `section` + `h2`, `article`, `footer`), full keyboard navigation, skip-to-content link.
- Calm, confident, content-first: the feel of personal sites made by thoughtful designers and engineers.

**Don't**
- No purple/blue/pink gradients, gradient text, glowing borders, neon colors, glassmorphism or `backdrop-blur` cards.
- No animated blobs, particles, 3D objects, cursor trails or parallax.
- No typewriter/typing headline, no "Hi, I'm Tejas 👋", **no emojis anywhere in the UI**.
- No skill progress bars, percentage circles or rating stars.
- No oversized hero, huge shadows, bubbly heavily rounded cards (> 8px), or more than the palette in 7.2.
- No scroll-jacking, no reveal-on-scroll on every element, no hover zoom on images.
- No stock illustrations, no icon overload. Lucide only where an icon carries meaning, 16px, stroke 1.5.
- No default shadcn look: remove default shadows, re-map `--radius`, `--ring`, `--primary` etc. to our tokens.
- No "Download CV" floating button, no back-to-top button, no loading spinners on public pages.
- No marketing copy: avoid "passionate", "crafting digital experiences", "innovative". Write plain statements.

### 7.9 Design review checklist (must pass before closing any UI phase)

Claude Code runs through this list and writes the result (pass / fixed / n/a for each line) in the commit message body or the phase notes.

- [ ] Only tokens from 7.2–7.4 are used. Grep for hex colors and arbitrary values (`[#`, `shadow-`, `rounded-xl`, `rounded-full`, `gradient`, `blur`). Each hit is justified or removed.
- [ ] No emoji characters in rendered UI (grep `\p{Extended_Pictographic}` in `src/`).
- [ ] Text column ≤ 760px. Only galleries/grids are wider (≤ 1040px).
- [ ] Body prose is 17px / 1.7, measure ≤ 65ch.
- [ ] Only weights 400/500 (600 for admin table headers only).
- [ ] Accent appears only on links, focus rings, active nav and the primary admin button.
- [ ] Light and dark mode both checked. No pure black backgrounds, no neon.
- [ ] Contrast AA verified for text, muted text, placeholders and disabled states (use axe / Lighthouse).
- [ ] Every interactive element has a visible `:focus-visible` style. Tab order is logical. Skip link works.
- [ ] Animations ≤ 250ms, opacity/translate only, disabled with reduced motion (test via DevTools emulation).
- [ ] No shadows on the public site. Admin popovers only use the allowed hairline shadow.
- [ ] Images: consistent ratios, 1px frame, `alt` text present, `sizes` set, no layout shift.
- [ ] Mobile at 360px and 390px wide: no horizontal scroll, tap targets ≥ 40px, nav fits.
- [ ] Empty states are plain sentences ("No messages yet."), not illustrations.
- [ ] Copy is plain and specific. No buzzwords or exclamation marks.
- [ ] Print preview (home and a project page) is clean: no nav/footer/form, black text on white, links show URLs.
- [ ] Squint test: the page reads as typography and whitespace first. Nothing glows, moves or shouts.

---

## 8. Auth and security design

### 8.1 Admin credentials
- Single admin. Credentials come from env vars only:
  - `ADMIN_EMAIL`
  - `ADMIN_PASSWORD_HASH`: a bcrypt hash (cost 12) **base64-encoded**. bcrypt hashes contain `$`, which Next.js's env loader can expand and corrupt. Base64 avoids that. `lib/auth/password.ts` decodes it before `bcrypt.compare`.
- `npm run hash-password` (in `scripts/hash-password.ts`) prompts for a password and prints the base64 hash. Never log or commit the plain password.
- No sign-up route and no user table.

### 8.2 Session
- On successful login: sign a JWT with `jose` (HS256, secret `AUTH_SECRET`, ≥ 32 random bytes), with claims `{ sub: ADMIN_EMAIL, role: "admin" }`, `iat`, `exp = 7 days`, `iss = SITE_URL`.
- Cookie `admin_session`: `httpOnly`, `secure` (in production), `sameSite: "strict"`, `path: "/"`, `maxAge: 7d`.
- Logout clears the cookie. Rotating `AUTH_SECRET` logs out all sessions.

### 8.3 Route protection (defense in depth)
1. **Middleware/proxy** matches `/admin/:path*` (except `/admin/login`) and `/api/admin/:path*`. It verifies the JWT. Pages redirect to `/admin/login?next=...`. APIs return 401 JSON.
2. **`requireAdmin()`** is called at the top of the admin `(panel)/layout.tsx` and at the top of **every** `/api/admin/*` handler and `/api/auth/logout`. Middleware alone is not trusted (it has been bypassed in past Next.js vulnerabilities).
3. **Origin check** on all mutating requests: reject when `Origin` is missing or isn't `SITE_URL` (403).
4. The `next` redirect parameter is only accepted if it starts with `/admin`, which prevents open redirects.

### 8.4 Rate limiting
- `lib/security/rate-limit.ts`: a fixed-window counter in the `RateLimit` table (survives restarts, no extra service). Key = `{scope}:{sha256(ip + IP_HASH_SALT)}`.
- Login: 5 attempts per 15 min per IP, plus a global 20 per 15 min. On limit: 429 with `Retry-After`.
- Contact: 5 per 10 min per IP.
- IP comes from the first entry of `x-forwarded-for` (Render sets it), with a fallback to `"unknown"`.
- Old rows are deleted opportunistically (any row with `windowStart` older than 1 day, on 1% of requests).

### 8.5 Input, output and headers
- **Validation:** every handler parses the body with Zod `safeParse`. Unknown keys are stripped. Size limit: reject JSON bodies > 100KB (except Markdown fields, capped at 50k chars by schema).
- **Markdown:** `react-markdown` without `rehype-raw`, plus `rehype-sanitize` (default schema, allow `className` on code). Links get `rel="noopener noreferrer"` and `target="_blank"` when external. `javascript:` URLs are dropped.
- **Embeds:** only YouTube (`youtube-nocookie.com`) and Vimeo (`player.vimeo.com` with `dnt=1`) iframes, built from parsed IDs. Never from raw user HTML.
- **Security headers** (`next.config.ts` → `headers()`):
  - `Content-Security-Policy`: `default-src 'self'; img-src 'self' data: blob: https://res.cloudinary.com https://i.ytimg.com https://i.vimeocdn.com; media-src 'self' https://res.cloudinary.com; frame-src https://www.youtube-nocookie.com https://player.vimeo.com; connect-src 'self' https://api.cloudinary.com; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; font-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`. (`'unsafe-inline'` for scripts is a trade-off that keeps pages static. Nonce-based CSP forces dynamic rendering. Note it as a future hardening item.)
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()`
  - `X-Frame-Options: DENY`
- **Secrets:** only `NEXT_PUBLIC_SITE_URL` (and optionally `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`) are exposed to the client. `lib/env.ts` validates server env at boot with Zod and is imported only from server code (`import "server-only"`).
- **Errors:** never return stack traces. Log server-side with a short request id.
- **Admin pages** send `X-Robots-Tag: noindex, nofollow` and are disallowed in robots.txt.

### 8.6 Instant updates without redeploy
- Public pages are statically rendered and cached.
- `lib/revalidate.ts` exports `revalidatePublic()`, which calls `revalidatePath("/", "layout")`. That invalidates every public page (the site is small, so it's simple and always correct).
- Every successful admin write calls it before responding. Acceptance: an edit in admin shows on the public page after a normal refresh.

---

## 9. Media upload flow

### 9.1 Cloudinary setup (Phase 4, owner does once)
1. Create a free Cloudinary account and note the cloud name, API key and API secret.
2. Settings → Security: enable **"Allow delivery of PDF and ZIP files"** (free accounts block PDF delivery by default; verify the current setting name).
3. Folder convention: `portfolio/{env}/projects/{projectId}/`, `portfolio/{env}/profile/`, `portfolio/{env}/resume/`, `portfolio/{env}/og/`, where `{env}` = `dev` or `prod`.
4. Check current free-plan limits (credits, max image size, max video size) in Cloudinary's docs and set `MAX_IMAGE_MB` / `MAX_VIDEO_MB` env values below them (defaults 10 / 100).

### 9.2 Signed direct upload (images, short videos, resume)

```
Admin browser                 Next.js API                    Cloudinary
     │  select file(s)             │                              │
     │  validate type/size locally │                              │
     │── POST /api/admin/media/sign {usage, resourceType, projectId}│
     │                             │ requireAdmin + Zod           │
     │                             │ build params {timestamp,     │
     │                             │  folder, (public_id)}        │
     │                             │ signature = api_sign_request │
     │◀── {cloudName, apiKey, timestamp, folder, signature} ──────│
     │── POST https://api.cloudinary.com/v1_1/{cloud}/{type}/upload (multipart, XHR for progress) ─▶│
     │◀──────────────────────── {public_id, secure_url, width, height, bytes, format, duration} ──│
     │── POST /api/admin/media {publicId, secureUrl, ..., usage, projectId} ─▶│
     │                             │ verify publicId starts with   │
     │                             │ the expected folder           │
     │                             │ create Media row, revalidate  │
     │◀── 201 {data: Media} ───────│                              │
```

- The API secret never leaves the server. Signatures include `timestamp` and `folder`, so a signature can't be reused for another folder, and Cloudinary rejects stale timestamps.
- Allowed types: images `image/jpeg, image/png, image/webp, image/avif`. Video `video/mp4, video/webm`. Resume `application/pdf` (uploaded with `resource_type: "raw"` or `image` depending on what works with PDF delivery; test both and document the result).
- Multiple images upload in parallel (max 3 at a time), each with its own progress bar.
- If the record step fails after a successful upload, the client calls `DELETE` cleanup through `/api/admin/media/sign`'s companion: simplest is to retry the record step, and `scripts/cleanup-orphans.ts` catches leftovers.

### 9.3 Long videos (embeds)
- Admin pastes a YouTube or Vimeo URL. `lib/embeds.ts` parses these forms: `youtube.com/watch?v=`, `youtu.be/`, `youtube.com/shorts/`, `youtube.com/embed/`, `vimeo.com/{id}`, `player.vimeo.com/video/{id}`. Invalid input gives a field error.
- Stored as `Media { kind: VIDEO, provider: YOUTUBE|VIMEO, embedId, url: canonical, posterUrl }`. The poster for YouTube is `https://i.ytimg.com/vi/{id}/hqdefault.jpg`. Vimeo uses a static placeholder frame with the title unless the owner uploads a poster.
- Public page renders an **embed facade**: poster + "Play video" button. The iframe loads only after a click (good for performance and privacy).
- One video per project (`usage: PROJECT_VIDEO`). Adding a new one replaces the old after confirmation.

### 9.4 Uploaded video playback
- `<video controls preload="none" playsInline poster={...}>` with a Cloudinary-transformed source (`f_auto,q_auto`). The poster comes from Cloudinary's `so_1` frame (`.jpg`).

### 9.5 Images on the public site
- `next/image` with a **custom loader** (`lib/image-loader.ts`) that builds Cloudinary URLs: `.../image/upload/f_auto,q_auto,c_limit,w_{width}/{publicId}`. Optimization happens at Cloudinary, so Render's CPU and RAM aren't spent on it.
- Always pass `width`/`height` from the DB (no layout shift), plus `sizes` (e.g. card `"(min-width: 640px) 50vw, 100vw"`). Cover on project page uses `priority`. Everything else is lazy.
- `next.config.ts` → `images.remotePatterns` allows `res.cloudinary.com`.

### 9.6 Deletion
- **Delete one media item:** load row → if `publicId`, call `cloudinary.uploader.destroy(publicId, { resource_type, invalidate: true })` → delete row (Prisma sets `coverMediaId` to null on the project) → clear any `SiteSettings` reference pointing at it → revalidate. If Cloudinary fails, still delete the row, log the `publicId`, and show a warning toast ("Removed from site; Cloudinary cleanup failed and will be retried by the cleanup script").
- **Delete a project:** collect all its media `publicId`s → delete the project (cascade deletes media rows) → destroy assets on Cloudinary in batches (`api.delete_resources`, grouped by resource type) → revalidate.
- **Replace resume / photo / OG image:** upload the new file → update settings → destroy the old asset.
- **`scripts/cleanup-orphans.ts`:** lists assets under `portfolio/{env}/` via the Admin API, compares them with `Media.publicId`, prints orphans, and deletes them with `--delete`.

### 9.7 Admin media UI
- `MediaUploader`: a drop zone ("Drop images here or choose files"), with type/size checked before upload.
- `MediaGrid`: thumbnails in 4:3 frames. Each has an alt-text input (required, with a warning badge when empty), caption, "Set as cover" (shows "Cover" label when active), delete (with confirm), and drag handles to reorder.
- Cover rule: if a project has images but no cover, the first image becomes the cover automatically.

---

## 10. SEO and sharing

- **Base metadata** (`app/layout.tsx`): `metadataBase = new URL(SITE_URL)`, title template `"%s — Tejas Sangvi"`, default title from `SiteSettings.seoTitle`, description from `seoDescription`, `alternates.canonical`, `openGraph` (type `website`, siteName, locale `en_IN`), `twitter` (`summary_large_image`), icons, `themeColor` for light/dark.
- **Per page:** `generateMetadata` on `/about`, `/projects` and `/projects/[slug]` (project `seoTitle ?? title`, `seoDescription ?? summary`, canonical `/projects/{slug}`).
- **OG images (1200×630):**
  - If `SiteSettings.ogImageMediaId` is set, the home page uses that Cloudinary image (`c_fill,w_1200,h_630`).
  - Otherwise `app/opengraph-image.tsx` generates one with `next/og` `ImageResponse`: off-white background, name in the serif (Newsreader, from `public/fonts/`), headline in Geist, a hairline rule, and the site domain at the bottom in `--fg-muted`. No gradients.
  - `projects/[slug]/opengraph-image.tsx` uses the project cover (cropped 1200×630) with a bottom band carrying the title and name, or the typographic layout if there's no cover.
  - Test with LinkedIn Post Inspector, the opengraph.xyz preview, and sending the link to yourself on WhatsApp. LinkedIn caches previews, so re-inspect after changes.
- **`app/sitemap.ts`:** `/`, `/about`, `/projects`, and every published project with `lastModified = updatedAt`.
- **`app/robots.ts`:** allow `/`, disallow `/admin` and `/api`, sitemap URL.
- **JSON-LD** (`components/site/json-ld.tsx`, rendered in a `<script type="application/ld+json">`):
  - Home: `Person` — `name`, `jobTitle` (headline), `url`, `image` (photo), `email` (`mailto:`), `sameAs` (GitHub, LinkedIn, etc.), `alumniOf` (`CollegeOrUniversity` from Education), `knowsAbout` (top skills).
  - Project pages: `CreativeWork` (or `SoftwareSourceCode` when `repoUrl` exists) with `name`, `description`, `author` → Person, `dateCreated`, `url`, `image`, `codeRepository`.
- **Semantic headings:** exactly one `h1` per page.
- **Print stylesheet** (in `globals.css` `@media print`): hide header nav, footer, contact form, theme control, video and embed facades. Black text on white. Show URLs after external links (`a[href^="http"]::after { content: " (" attr(href) ")" }`). `break-inside: avoid` on experience items and project cards. 11pt base. Page margins 16mm.

---

## 11. Phased build plan

> Tick boxes (`- [x]`) as you go. At the end of each phase: run lint, typecheck and tests, run the design checklist (UI phases), commit, then **stop and tell the owner what to test**.

### Phase 0 — Setup, tooling, env, DB connection, design tokens

- [ ] Ask the owner: GitHub repo name, and whether they already have Neon and Cloudinary accounts.
- [ ] `npx create-next-app@latest` with TypeScript, ESLint, Tailwind, App Router, `src/` dir, import alias `@/*`. Use npm.
- [ ] Pin Node: `.node-version` = `24`, `"engines": { "node": ">=22 <25" }`.
- [ ] Add Prettier + `prettier-plugin-tailwindcss`. Scripts: `lint`, `typecheck` (`tsc --noEmit`), `format`, `test`, `test:e2e`.
- [ ] `tsconfig`: `strict`, `noUncheckedIndexedAccess`.
- [ ] Install dependencies: `prisma @prisma/client zod react-hook-form @hookform/resolvers jose bcryptjs cloudinary react-markdown remark-gfm rehype-sanitize motion @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities sonner lucide-react next-themes server-only` (+ `@prisma/adapter-pg pg` if Prisma 7+). Dev: `@types/bcryptjs vitest @vitejs/plugin-react @playwright/test tsx`.
- [ ] `npx shadcn@latest init`, then add: button, input, textarea, label, select, switch, dialog, alert-dialog, tabs, table, dropdown-menu, sonner. Restyle them to tokens immediately (remove shadows, set radius, map colors).
- [ ] Put design tokens in `globals.css` `@theme` (colors as CSS variables for light/dark, fonts, type scale, radius, widths). Remove unused Tailwind default colors from use with an ESLint rule or a review grep.
- [ ] Set up fonts with `next/font` (Geist Sans, Geist Mono, Newsreader) and expose them as CSS variables.
- [ ] Add `next-themes` `ThemeProvider` (attribute `class`, defaultTheme `system`, `disableTransitionOnChange`).
- [ ] Create `.env.example` (Appendix A) and `.env.local`. Write `lib/env.ts` with Zod validation.
- [ ] Neon: create the project and database. Put pooled and direct URLs in `.env.local`.
- [ ] `prisma init`, minimal schema, `lib/db.ts` singleton, `/api/health` (liveness + `?deep=1` DB check).
- [ ] Build a temporary `/styleguide` page (dev only, removed or 404 in production) that shows all tokens, type scale and components in both themes.
- [ ] Initialize git, add `.gitignore` (`.env*` except `.env.example`), first commit, push to GitHub.

### Phase 1 — Models and seed script

- [ ] Write the full `schema.prisma` from Section 4. `prisma migrate dev --name init`.
- [ ] Write Zod schemas in `lib/validation/*` for every entity (input + update variants). Export inferred types.
- [ ] Fill `content/seed-data.ts` from Appendix B. **Ask the owner** for the real values for the placeholders. Keep the bracketed placeholders for anything not provided.
- [ ] `prisma/seed.ts`: idempotent `upsert`s keyed by slug/name/singleton. Doesn't overwrite rows edited in admin unless run with `--reset`. Seed 3 placeholder projects as `PUBLISHED` (so pages have content) with neutral placeholder images (plain gray Cloudinary-free local SVG frames in `public/placeholders/`, so seeding works before Cloudinary exists).
- [ ] `package.json` → `"prisma": { "seed": "tsx prisma/seed.ts" }`. Scripts: `db:migrate`, `db:seed`, `db:reset`, `db:studio`.
- [ ] `scripts/check-placeholders.ts`: scans published DB content for `[` … `]` placeholder patterns and lists them.
- [ ] Unit tests for Zod schemas (valid/invalid cases) and `slug.ts`.

### Phase 2 — Public pages with seed data

- [ ] `lib/queries/*` (published-only, ordered, typed).
- [ ] `(site)/layout.tsx`: skip link, header, `<main id="content">`, footer, theme toggle.
- [ ] Home: Intro, Selected work, Experience, Research (hidden if empty), Achievements (hidden if empty), Contact section (form UI only, submit wired in Phase 5).
- [ ] `/about`: long bio (Markdown), Education, Skills (category: comma-separated list).
- [ ] `/projects` with `TagFilter` (client, `?tag=`, `aria-pressed`, "All", live result count announced via `aria-live="polite"`).
- [ ] `/projects/[slug]`: all sections from 6.1. `Markdown` renderer. `Gallery` + `Lightbox` (native `<dialog>`, focus trap, ← → Esc, focus returns to the thumbnail). `VideoPlayer` + `EmbedFacade`. Prev/next.
- [ ] `generateStaticParams` for projects. `notFound()` for unknown or draft slugs.
- [ ] `/resume` route handler (302 to current resume URL or 404).
- [ ] `FadeIn` wrapper (motion, reduced-motion aware) on `<main>` content only.
- [ ] Print styles.
- [ ] `not-found.tsx`, `error.tsx`.
- [ ] Run the design review checklist (7.9) on light, dark, mobile and print.

### Phase 3 — Admin auth

- [ ] `scripts/hash-password.ts` + `npm run hash-password`. Owner sets `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH`, `AUTH_SECRET`.
- [ ] `lib/auth/session.ts` (sign/verify/cookie), `password.ts`, `require-admin.ts`.
- [ ] `lib/security/rate-limit.ts`, `hash-ip.ts`, `origin-check.ts`.
- [ ] `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`.
- [ ] Middleware/proxy gate for `/admin/:path*` (except login) and `/api/admin/:path*`.
- [ ] `/admin/login` page (react-hook-form + Zod, generic error, disabled button while submitting, 429 message "Too many attempts. Try again in N minutes.").
- [ ] Admin shell: `(panel)/layout.tsx` with `requireAdmin()`, sidebar, top bar on mobile, logout, "View site ↗". Overview page with counts.
- [ ] `X-Robots-Tag: noindex` on admin. Security headers in `next.config.ts`.
- [ ] Unit tests: JWT sign/verify/expiry, password compare with base64 hash, rate limiter window logic.

### Phase 4 — Admin CRUD and media uploads

- [ ] `lib/api.ts`: `handler()` wrapper (requireAdmin + origin check + Zod parse + error mapping + revalidate on success).
- [ ] Generic admin building blocks: `DataTable`, `SortableTable` (dnd-kit, keyboard sensors), `ConfirmDelete`, `FormField`, `StringListInput`, `MetricsInput`, `MarkdownEditor` (Write/Preview tabs, split view ≥ 1280px, uses the public `Markdown` component), `StatusBadge`, toasts.
- [ ] Projects: list (status filter, reorder), create, edit, delete. Slug auto-generation with uniqueness check (409 → field error). Featured + status toggles. Publishing blocked without a cover + alt text (clear message).
- [ ] Experience, Research (publications), Achievements, Education, Social links: list + reorder + create/edit/delete.
- [ ] Skills: categories and skills inline editor with reorder.
- [ ] Settings page: profile fields, photo, resume, OG image, SEO, notification toggle.
- [ ] Cloudinary: `lib/cloudinary.ts`, sign route, media create/patch/reorder/delete routes, `MediaUploader`, `MediaGrid`, `EmbedUrlInput`, `SingleFileField`, cover selection, cleanup on project delete.
- [ ] `lib/image-loader.ts` + switch public images from placeholders to Cloudinary when `publicId` exists.
- [ ] `scripts/cleanup-orphans.ts`.
- [ ] Unsaved-changes guard and `Ctrl/⌘+S`.
- [ ] Confirm every write calls `revalidatePublic()`, and that changes appear on the public site after refresh.
- [ ] Unit tests: `embeds.ts` URL parsing, Markdown sanitization (script tags, `javascript:` links stripped).
- [ ] Design review checklist on all admin screens (light/dark, 1280px and 768px wide).

### Phase 5 — Contact form and inbox

- [ ] `POST /api/contact`: Zod, honeypot (`company` must be empty → respond 201 but don't store, so bots learn nothing), minimum fill time (`ts` from form render must be ≥ 3s old and ≤ 1 day), rate limit, store `Message` with `ipHash` + `userAgent`.
- [ ] `lib/email.ts`: if `RESEND_API_KEY` and `NOTIFY_EMAIL` are set and `SiteSettings.notifyOnMessage` is on, send a plain-text email ("New message from {name}", reply-to sender). Failure is logged and doesn't fail the request.
- [ ] `ContactForm` (client): labels, inline errors, disabled state while sending, success replaces the form with "Thanks — your message was sent. I'll reply to {email}.", error toast. Honeypot hidden with an `sr-only`-style off-screen class + `tabIndex={-1}` + `autoComplete="off"` + `aria-hidden`.
- [ ] Admin inbox: list (unread first filter), detail panel, mark read/unread, delete with confirm, unread count in sidebar.
- [ ] e2e test: submit form → appears in inbox.

### Phase 6 — SEO, performance, accessibility, design polish

- [ ] Metadata, canonical URLs, `sitemap.ts`, `robots.ts`, JSON-LD (Person, CreativeWork).
- [ ] OG images (default, settings override, per project). Test the preview tools listed in Section 10.
- [ ] Favicon + `icon.svg` (simple monogram "TS" in Newsreader on off-white; plain, no gradient).
- [ ] Performance: check bundle (`next build` output). Public pages should ship minimal client JS (only filter, lightbox, contact form, theme toggle, fade-in). Lazy-load the lightbox and dnd-kit. Fonts with `display: swap` and only needed subsets/weights. `priority` only on above-the-fold images.
- [ ] Lighthouse (mobile, production build via `next start`) on `/`, `/projects`, a project page and `/about`: ≥ 95 in all four categories. Fix and record scores in phase notes.
- [ ] Accessibility: axe DevTools pass, keyboard-only walkthrough of public site and admin, screen-reader spot check (VoiceOver or NVDA) of home and lightbox.
- [ ] Copy review: remove placeholder phrasing, run `check-placeholders`.
- [ ] Remove `/styleguide` from production (or 404 when `NODE_ENV=production`).
- [ ] Full design review checklist (7.9), final pass.

### Phase 7 — Deploy to Render

- [ ] Write `render.yaml` (Section 14.2). Commit.
- [ ] Owner creates the Render Blueprint from the repo and fills secret env vars.
- [ ] Production Neon branch/database. Migrations run in the build. Run seed once (`--prod-safe`: only creates missing singletons/categories, never overwrites).
- [ ] Cloudinary `prod` folder in use (`CLOUDINARY_FOLDER_ENV=prod`).
- [ ] Set `SITE_URL` / `NEXT_PUBLIC_SITE_URL` to the Render URL (or custom domain).
- [ ] Verify health check, login, an end-to-end edit, upload, contact message, email notification, OG previews and sitemap on the live URL.
- [ ] Optional custom domain + HTTPS.
- [ ] Decide the cold-start approach (Section 14.6) with the owner.
- [ ] README: local setup, env vars, scripts, deploy, how to change the admin password, how to replace the resume.

---

## 12. Acceptance criteria per phase

**Phase 0**
- `npm run dev` serves the default page. `npm run lint`, `npm run typecheck` and `npm run build` pass.
- `GET /api/health` → `{status:"ok"}`. `GET /api/health?deep=1` → `db:"ok"` against Neon.
- `/styleguide` (dev) shows all tokens in light and dark, matching Section 7. No shadcn default styling visible.
- App crashes at boot with a clear message if a required env var is missing.

**Phase 1**
- `npm run db:migrate && npm run db:seed` on an empty DB creates settings, education, skills, social links, experience and 3 published placeholder projects. Running seed twice creates no duplicates.
- Prisma Studio shows all models with the fields from Section 4.
- Validation unit tests pass.

**Phase 2**
- With seed data: home, about, projects list, each project page and resume redirect all render correctly on 360px, 768px and 1280px widths, in light and dark mode.
- Research and Achievements sections disappear when their tables are empty, and reappear when rows exist.
- Tag filter works with mouse and keyboard and updates the URL. Reload keeps the filter.
- Lightbox works with keyboard (arrows, Esc) and returns focus. Embed facade loads the iframe only on click.
- Draft project slug returns 404.
- Print preview is clean.
- Design checklist passed and recorded.

**Phase 3**
- Visiting `/admin` while logged out redirects to `/admin/login`. `curl -X POST /api/admin/projects` without a cookie → 401.
- Correct credentials log in. Wrong ones show a generic error. The 6th wrong attempt within 15 min → 429.
- Cookie is `HttpOnly`, `Secure` (prod), `SameSite=Strict`.
- Mutating request with a foreign `Origin` → 403.
- Logout clears the session, and the back button doesn't reveal admin data (pages are dynamic and re-check).

**Phase 4**
- Every entity can be created, edited, reordered (where applicable) and deleted from admin, with validation errors on fields, confirm dialogs and toasts.
- Edits show on the public site after a browser refresh, with no redeploy or restart.
- Images upload directly to Cloudinary with progress. Thumbnails, alt text, cover choice and reorder work. Public pages show Cloudinary images with correct sizes.
- Uploaded short video plays. A YouTube URL and a Vimeo URL both become working facades. Invalid URLs show a field error.
- Deleting a media item, or a project, removes the assets from Cloudinary (verified in the Cloudinary console).
- Replacing the resume makes `/resume` serve the new PDF. The old asset is deleted.
- Publishing a project without cover/alt text is blocked with a clear message.

**Phase 5**
- Valid submission → stored message, success state, optional email arrives.
- Honeypot-filled submission → 201 but nothing stored. Instant (< 3s) submission is rejected silently the same way. The 6th submission in 10 minutes → 429 with a friendly message.
- Inbox shows unread count. Mark read/unread and delete work.

**Phase 6**
- Lighthouse mobile ≥ 95 in Performance, Accessibility, Best Practices and SEO on the four key pages (scores recorded).
- `sitemap.xml`, `robots.txt` and JSON-LD validate (Google Rich Results Test / Schema.org validator).
- LinkedIn Post Inspector and WhatsApp show the correct title, description and image for home and a project.
- Zero axe violations (serious/critical). Full keyboard navigation works.
- No placeholder text on published pages (`check-placeholders` clean, or the owner explicitly accepts the remaining ones).

**Phase 7**
- Live Render URL serves the site over HTTPS. A push to `main` triggers an auto-deploy.
- Health check passes in the Render dashboard.
- All Phase 3–5 checks pass on production.
- README lets someone set up the project from scratch.

---

## 13. Testing checklist

### 13.1 Automated (Vitest)
- [ ] Zod schemas: each entity accepts a valid fixture and rejects missing required fields, bad URLs, too-long strings, bad dates (`endDate < startDate`).
- [ ] `slug.ts`: unicode, spaces, punctuation, collisions (`-2` suffix logic).
- [ ] `embeds.ts`: all supported YouTube/Vimeo URL forms → IDs. Malicious/other URLs → error.
- [ ] `session.ts`: valid token verifies. Tampered, expired, wrong-secret tokens fail.
- [ ] `password.ts`: base64 hash decode + compare.
- [ ] `rate-limit.ts`: counts within a window, resets after the window (use a test DB or mock the Prisma client).
- [ ] Markdown: `<script>`, `onerror=`, `javascript:` links are removed. GFM tables and code blocks render.
- [ ] `dates.ts`: "Present" handling, same-month ranges.

### 13.2 Automated (Playwright smoke, against `next build && next start` with a seeded test DB)
- [ ] Home renders name, headline and links. No console errors.
- [ ] Projects filter by tag. Project page opens, lightbox opens and closes with Esc.
- [ ] `/admin` redirects to login. Login with test creds → overview. Logout works.
- [ ] Create a draft project in admin → not visible publicly. Publish (with a seeded image) → visible.
- [ ] Contact form submit → message appears in admin inbox.

### 13.3 Manual
- [ ] Real phones: one Android (Chrome) and one iPhone (Safari), on slow 4G throttling.
- [ ] Light/dark/system theme switching. No flash on reload.
- [ ] Reduced motion setting on → no animations.
- [ ] Keyboard-only: whole public site and every admin form.
- [ ] Screen reader: home, project page, lightbox, contact form errors.
- [ ] Print: home and one project page to PDF.
- [ ] Upload edge cases: 15MB image (rejected client-side), HEIC (rejected with message), 3 images at once, network drop mid-upload (error, retry).
- [ ] Delete flows: media item, project with media, resume replace. Verify in Cloudinary.
- [ ] Link previews: LinkedIn, WhatsApp, Gmail, Slack.
- [ ] Security spot checks: admin API without a cookie, with an expired cookie, with a forged `Origin`. Login brute force → 429. View page source has no secrets. Response headers present (check securityheaders.com).
- [ ] Cold start: open the site after 20+ minutes idle on Render free tier and note the delay.

---

## 14. Render deployment guide

> Render's plans, limits and settings change. Check each item against Render's current docs while doing this phase.

### 14.1 Before you start
1. Code is on GitHub (`main` branch). `npm run build` passes locally.
2. Neon production database created. Copy the **pooled** connection string (`DATABASE_URL`) and the **direct** one (`DIRECT_URL`).
3. Cloudinary credentials ready, PDF delivery enabled.
4. Generate secrets: `AUTH_SECRET` and `IP_HASH_SALT` (`openssl rand -base64 48` each), and `ADMIN_PASSWORD_HASH` (`npm run hash-password`).
5. (Optional) Resend account + verified sender domain, or Resend's test sender while testing.

### 14.2 `render.yaml` (Blueprint)

```yaml
services:
  - type: web
    name: tejas-portfolio
    runtime: node
    plan: free                 # change to starter to avoid cold starts
    region: singapore          # closest Render region to India; check current list
    branch: main
    autoDeploy: true
    buildCommand: npm ci && npx prisma generate && npx prisma migrate deploy && npm run build
    startCommand: npm run start
    healthCheckPath: /api/health
    envVars:
      - key: NODE_VERSION
        value: "24"
      - key: NODE_ENV
        value: production
      - key: NEXT_TELEMETRY_DISABLED
        value: "1"
      - key: SITE_URL
        sync: false
      - key: NEXT_PUBLIC_SITE_URL
        sync: false
      - key: DATABASE_URL
        sync: false
      - key: DIRECT_URL
        sync: false
      - key: AUTH_SECRET
        generateValue: true
      - key: IP_HASH_SALT
        generateValue: true
      - key: ADMIN_EMAIL
        sync: false
      - key: ADMIN_PASSWORD_HASH
        sync: false
      - key: CLOUDINARY_CLOUD_NAME
        sync: false
      - key: CLOUDINARY_API_KEY
        sync: false
      - key: CLOUDINARY_API_SECRET
        sync: false
      - key: NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME
        sync: false
      - key: CLOUDINARY_FOLDER_ENV
        value: prod
      - key: MAX_IMAGE_MB
        value: "10"
      - key: MAX_VIDEO_MB
        value: "100"
      - key: RESEND_API_KEY
        sync: false
      - key: NOTIFY_EMAIL
        sync: false
      - key: EMAIL_FROM
        sync: false
```

`package.json` scripts used by Render:

```json
{
  "scripts": {
    "build": "next build",
    "start": "next start -H 0.0.0.0 -p ${PORT:-3000}"
  }
}
```

Notes:
- `NEXT_PUBLIC_*` values are baked in at **build** time. After changing them, trigger a new deploy.
- Running `prisma migrate deploy` in the build command is fine for a single instance. (Render's separate pre-deploy command may be limited to paid plans; check.)
- The free instance has limited RAM. If `next build` runs out of memory, add `NODE_OPTIONS=--max-old-space-size=460` or move to a paid instance.

### 14.3 Create the service
1. Render dashboard → **New → Blueprint** → connect GitHub → choose the repo. Render reads `render.yaml`.
2. Fill every `sync: false` variable when prompted. For the first deploy, set `SITE_URL` and `NEXT_PUBLIC_SITE_URL` to `https://tejas-portfolio.onrender.com` (the exact URL Render shows), then redeploy once you know it.
3. Deploy. Watch the logs for migrate and build. Wait until the health check is green.
4. Seed production once: Render dashboard → service → **Shell** (if available on your plan) → `npm run db:seed -- --prod-safe`. If Shell isn't available on free, run the seed **locally** with `DATABASE_URL`/`DIRECT_URL` pointed at the production Neon database.
5. Open `/admin/login`, sign in, and replace placeholders with real content: photo, resume, projects, OG image.

**Dashboard alternative (no Blueprint):** New → Web Service → repo → Runtime Node → Build command and Start command as above → Health check path `/api/health` → add the same env vars → Create.

### 14.4 Auto-deploy
- With `autoDeploy: true`, every push to `main` deploys. Use feature branches and merge when a phase is done.
- Content edits made in admin **don't** need a deploy (they're stored in the DB and Cloudinary).

### 14.5 Custom domain (optional)
1. Service → Settings → Custom Domains → add `tejassangvi.com` and `www.tejassangvi.com` (example).
2. Add the DNS records Render shows at your registrar (usually a CNAME for `www`, and an A/ALIAS record for the apex).
3. Wait for verification. Render issues a TLS certificate automatically.
4. Update `SITE_URL` and `NEXT_PUBLIC_SITE_URL` to the custom domain and redeploy. Add a redirect so `onrender.com` and `www` go to the canonical host (`next.config.ts` redirects with a `has: [{ type: "host" }]` rule).
5. Re-check OG previews (LinkedIn Post Inspector) because the URL changed.

### 14.6 Free-tier limitations (verify in current docs) and workarounds
- **Cold starts:** free web services spin down after a period of inactivity (historically ~15 minutes), and the first request after that can take tens of seconds. A recruiter opening the link may hit this.
  - Workaround A (recommended before sending the link widely): upgrade the web service to the cheapest paid instance.
  - Workaround B: an external uptime monitor (e.g. UptimeRobot, cron-job.org) pings `/api/health` every 10–14 minutes. Check that Render's monthly free instance hours cover an always-on service and that this is allowed by Render's current terms.
  - Workaround C: keep the health route liveness-only (no DB) so pings stay cheap. Neon may still cold-start (~1s) on the first real query.
- **Monthly free instance hours and bandwidth caps:** check the current numbers.
- **Ephemeral disk:** already handled. Nothing is written to disk.
- **Outbound SMTP may be restricted on free instances:** already handled by using Resend's HTTP API.
- **Build minutes and RAM:** keep dependencies lean. See the memory note in 14.2.

### 14.7 Post-deploy checks
- [ ] `https://…/api/health` → ok. `?deep=1` → db ok.
- [ ] Home, about, projects, a project page, `/resume`, `/sitemap.xml`, `/robots.txt`.
- [ ] Admin login, edit a project title → visible after refresh.
- [ ] Upload an image, delete it → gone from Cloudinary.
- [ ] Send a contact message → inbox (+ email).
- [ ] Security headers present. Cookie flags correct.
- [ ] Lighthouse on the live URL (warm instance).

---

## 15. Working rules for Claude Code

1. **One phase at a time.** Don't start the next phase until the owner confirms the current one works. At the end of each phase, give a short summary: what was built, how to test it (exact URLs/commands), and anything that needs the owner.
2. **Ask before big decisions.** Examples: adding a dependency not listed here, changing the schema shape, changing a route structure, deviating from the design system, choosing between paid and free services, anything that deletes data. Small implementation details are yours to decide.
3. **The design system is law.** Use only the tokens and components in Section 7. Never add decorative effects (gradients, shadows, blur, glows, animations, emojis, illustrations) that aren't in it, even if they seem nice. If something feels missing, ask.
4. **Never hardcode secrets.** All secrets come from env vars validated in `lib/env.ts`. Never commit `.env*` (except `.env.example`). Never print secrets in logs or responses.
5. **Small, typed components.** TypeScript `strict`, no `any` (use `unknown` + narrowing). Components ≤ ~150 lines. One component per file. Server components by default.
6. **Validate on the server, always.** Client validation is only for UX.
7. **Commit after each phase** (and at sensible points inside a phase) with clear conventional messages, e.g. `feat(phase-2): public project pages with gallery and lightbox`, `fix(admin): keep cover when reordering media`. Include the design checklist result in the body for UI phases.
8. **Update this file.** Tick checkboxes as tasks complete. Add a short `> Note:` under a task when you made a decision or deviation worth remembering. Never delete requirements. If one turns out wrong, strike it through (`~~…~~`) with a reason, after asking the owner.
9. **Keep quality gates green.** Before every commit: `npm run lint && npm run typecheck && npm test`. Before closing a phase: also `npm run build`.
10. **Content honesty.** Don't invent facts about Tejas (metrics, employers, awards). Use the provided data or clearly marked placeholders, and list remaining placeholders at the end of each phase.
11. **Check current docs for version-sensitive APIs** (Next.js middleware/proxy and caching, Prisma 7 config, Tailwind v4 config, Render settings, Cloudinary limits) rather than relying on memory.
12. **Stop and report** if a step fails twice in the same way. Explain what was tried and propose options.

---

## 16. Future improvements

- **Privacy-friendly analytics:** Plausible, Umami (self-hosted on Neon) or Vercel-style lightweight counters. No cookie banner needed if cookieless.
- **Blog / notes:** `Post` model with Markdown, RSS feed, reading time.
- **View counter per project:** `ProjectView` table with daily aggregates (hashed IP, de-duplicated per day). Shown only in admin.
- **Multiple resume versions:** `Resume` model (label, file, isDefault). Routes like `/resume/ml`. Track which version was downloaded.
- **Nonce-based strict CSP** (drop `'unsafe-inline'` scripts).
- **Two-factor login** (TOTP) for admin.
- **Draft preview links:** signed URLs to preview unpublished projects.
- **Automated Lighthouse CI** on pull requests (GitHub Actions).
- **Image alt-text helper** and an image-dimension audit in admin.
- **Backups:** scheduled `pg_dump` to Cloudinary raw or a GitHub Action artifact. Export/import of all content as JSON.
- **Case-study templates:** a starting Markdown skeleton in the editor for new projects.

---

## Appendix A — `.env.example`

```bash
# ── Site ───────────────────────────────────────────────
SITE_URL=http://localhost:3000
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# ── Database (Neon) ────────────────────────────────────
# Pooled connection (runtime)
DATABASE_URL=postgresql://USER:PASSWORD@HOST-pooler.REGION.aws.neon.tech/DB?sslmode=require
# Direct connection (migrations)
DIRECT_URL=postgresql://USER:PASSWORD@HOST.REGION.aws.neon.tech/DB?sslmode=require

# ── Auth ───────────────────────────────────────────────
ADMIN_EMAIL=you@example.com
# base64-encoded bcrypt hash. Generate with: npm run hash-password
ADMIN_PASSWORD_HASH=
# at least 32 random bytes, e.g. `openssl rand -base64 48`
AUTH_SECRET=
# salt for hashing IPs in rate limiting and messages
IP_HASH_SALT=

# ── Cloudinary ─────────────────────────────────────────
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=
# dev | prod — selects the folder prefix portfolio/{env}/
CLOUDINARY_FOLDER_ENV=dev
MAX_IMAGE_MB=10
MAX_VIDEO_MB=100

# ── Email notifications (optional) ─────────────────────
RESEND_API_KEY=
NOTIFY_EMAIL=
EMAIL_FROM="Portfolio <noreply@yourdomain.com>"
```

---

## Appendix B — Seed data (`content/seed-data.ts`)

> **Claude Code:** before Phase 1's seed, ask the owner to fill every `[...]` value. Keep any unfilled value as the literal placeholder so `check-placeholders` can find it. Omit Research/Achievements entries entirely if the owner says to remove them; the sections then hide automatically.

```ts
export const seed = {
  settings: {
    fullName: "Tejas Sangvi",
    headline: "[e.g. Software Engineer — Full-Stack & ML]",
    shortBio:
      "[2–3 plain sentences: what you build, what you're good at, what you're looking for. e.g. 'I build full-stack web apps and ML systems. Final-year [Branch] student at [College]. Looking for fresher software engineering roles.']",
    longBioMd: "[Longer bio in Markdown: background, interests, how you work.]",
    location: "[City, Country]",
    email: "[email address]",
    availability: "[e.g. Open to fresher Software Engineer roles]",
    seoTitle: "Tejas Sangvi — [Headline]",
    seoDescription: "[One sentence, ≤ 160 chars, for search results and link previews.]",
  },

  education: [
    {
      institution: "[College]",
      degree: "[Degree]",
      field: "[Branch]",
      location: "[City]",
      startYear: 0, // [Start year]
      endYear: 0,   // [End year]
    },
  ],

  skillCategories: [
    { name: "Languages", skills: ["[e.g. TypeScript]", "[Python]", "[Java]"] },
    { name: "Frontend", skills: ["[React]", "[Next.js]", "[Tailwind CSS]"] },
    { name: "Backend", skills: ["[Node.js]", "[PostgreSQL]", "[REST APIs]"] },
    { name: "ML", skills: ["[PyTorch]", "[scikit-learn]"] },
    { name: "Tools", skills: ["[Git]", "[Docker]", "[Linux]"] },
  ],

  experience: [
    {
      company: "[Company]",
      role: "[Role]",
      employmentType: "INTERNSHIP",
      location: "[Location or Remote]",
      startDate: "[YYYY-MM]",
      endDate: "[YYYY-MM or null for Present]",
      bullets: ["[One line about what you did]"],
      techStack: ["[Tech]"],
    },
    {
      company: "[Company]",
      role: "[Role]",
      employmentType: "INTERNSHIP",
      location: "[Location or Remote]",
      startDate: "[YYYY-MM]",
      endDate: "[YYYY-MM or null]",
      bullets: ["[One line]"],
      techStack: ["[Tech]"],
    },
  ],

  projects: [
    {
      slug: "project-1",
      title: "[Project 1]",
      summary: "[One-line description]",
      descriptionMd:
        "## Problem\n[What problem this solves]\n\n## Approach\n[How you built it]\n\n## My role\n[What you did]\n\n## Results\n[Outcome, numbers if any]",
      tags: ["[Tag]"],
      techStack: ["[Tech]"],
      highlights: ["[Highlight]"],
      metrics: [],
      featured: true,
      status: "PUBLISHED",
    },
    {
      slug: "project-2",
      title: "[Project 2]",
      summary: "[One-line description]",
      descriptionMd: "## Problem\n[...]\n\n## Approach\n[...]\n\n## My role\n[...]\n\n## Results\n[...]",
      tags: ["[Tag]"],
      techStack: ["[Tech]"],
      highlights: [],
      metrics: [],
      featured: true,
      status: "PUBLISHED",
    },
    {
      slug: "project-3",
      title: "[Project 3]",
      summary: "[One-line description]",
      descriptionMd: "## Problem\n[...]\n\n## Approach\n[...]\n\n## My role\n[...]\n\n## Results\n[...]",
      tags: ["[Tag]"],
      techStack: ["[Tech]"],
      highlights: [],
      metrics: [],
      featured: false,
      status: "PUBLISHED",
    },
  ],

  // Remove this array (or leave empty) if there is no research yet.
  publications: [
    {
      title: "[Title]",
      authors: ["[Co-author]", "Tejas Sangvi"],
      venue: "[Venue]",
      year: 0, // [Year]
      pubStatus: "UNDER_REVIEW", // [status]
    },
  ],

  // Remove this array (or leave empty) if not needed.
  achievements: [{ title: "[Achievement / hackathon]", issuer: "[Organiser]", date: "[YYYY-MM]" }],

  socialLinks: [
    { kind: "GITHUB", label: "GitHub", url: "[GitHub URL]", showInIntro: true },
    { kind: "LINKEDIN", label: "LinkedIn", url: "[LinkedIn URL]", showInIntro: true },
    { kind: "EMAIL", label: "Email", url: "mailto:[email address]", showInIntro: true },
  ],
} as const;
```
