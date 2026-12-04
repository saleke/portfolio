# Solomon Aleke | Developer Portfolio

An accessible, responsive developer portfolio for presenting my projects,
technical direction, and current learning honestly and clearly.

The portfolio presents my projects, the technologies I work with, and the
technical direction I am developing. All of it is editable from a
password-protected admin area without touching code.

## Backend project evidence

* **[FrankLucy Operations Platform](https://saleke.is-a.dev/projects/franklucy-operations-platform):**
  [Signed staff sessions](https://github.com/saleke/franklucy/blob/main/src/lib/auth.ts),
  branch permissions, and transactional checkout. Review the
  [Prisma schema](https://github.com/saleke/franklucy/blob/main/prisma/schema.prisma),
  [SQL migrations](https://github.com/saleke/franklucy/tree/main/prisma/migrations),
  [service tests](https://github.com/saleke/franklucy/blob/main/scripts/operations.test.ts), and
  [HTTP tests](https://github.com/saleke/franklucy/blob/main/scripts/http.test.ts).
  The [Vercel deployment](https://franklucy-8xva.vercel.app/) requires staff sign-in;
  the [local verification steps](https://github.com/saleke/franklucy#operations-and-verification)
  use a disposable PostgreSQL database and synthetic records.
* **[Nexus](https://saleke.is-a.dev/projects/nexus):** Token-authenticated FastAPI
  ingestion, pgvector search, and retryable event delivery. See the
  [API request and response examples](https://github.com/saleke/nexus#api--integration-specification),
  [PostgreSQL schema](https://github.com/saleke/nexus/blob/main/post_clustering_pipeline/schema.sql),
  and [pytest suites](https://github.com/saleke/nexus/tree/main/tests).
  The [local Compose stack](https://github.com/saleke/nexus#docker-compose-recommended)
  serves the interactive API specification at `/docs`.
* **[Tenfo](https://saleke.is-a.dev/projects/tenfo):** Versioned work briefs and
  explicit approvals for AI-assisted scoping. Review the
  [Drizzle migrations](https://github.com/saleke/workpay/tree/main/packages/shared/drizzle),
  [session tests](https://github.com/saleke/workpay/blob/main/apps/web/tests/server/session.test.ts),
  [intake tests](https://github.com/saleke/workpay/blob/main/packages/shared/src/domain/intake/intake.test.ts),
  and [payment policy tests](https://github.com/saleke/workpay/blob/main/packages/shared/src/domain/payments/policy.test.ts).
  The [hosted beta](https://workpay-beta.56.228.111.53.sslip.io/) opens at sign-in.
  Payment evaluation uses PayPal Sandbox or simulated payments.
* **[Groupie Tracker](https://saleke.is-a.dev/projects/groupie-tracker):** Standard-library
  Go [HTTP and JSON handlers](https://github.com/saleke/groupie-tracker/blob/main/internal/web/handlers.go),
  with a cache and embedded offline catalog. The
  [handler tests](https://github.com/saleke/groupie-tracker/blob/main/internal/web/web_test.go)
  and [catalog-store tests](https://github.com/saleke/groupie-tracker/blob/main/internal/catalog/store_test.go)
  are part of the race-checked suite: `go test -race ./...`.
  In a local check with the upstream returning `503`, `GET /api/status` returned
  `200` with `source: "snapshot"`, and `GET /api/artists` returned the offline catalog.
* **This portfolio:** The [GitHub Actions workflow](.github/workflows/ci.yml) runs
  type checking, linting, content validation, the production build, and
  [Playwright tests](tests/e2e) for the public site and admin sign-in.

## Tech Stack

* **Next.js** | React framework
* **React** | UI development
* **TypeScript** | Type-safe application development
* **Tailwind CSS** | Base layer and preflight reset
* **CSS** | Component styling, hand written in `app/globals.css`
* **Zod** | Runtime validation for every content document
* **Vercel** | Deployment
* **Git & GitHub** | Version control

Component styling is written by hand in `app/globals.css`, using CSS custom
properties for the design tokens.

## Developer Stack

My broader technical stack includes:

* Go
* Python
* TypeScript
* React
* Next.js
* PostgreSQL

## Current Direction

* Full Stack Web Development
* AI Integration
* Cybersecurity
* Artificial Intelligence and Machine Learning
* Networking
* Software Engineering

## Projects

Each substantial project has its own case-study page covering:

* The problem being solved
* The implementation
* Technologies used
* Technical decisions
* Key features
* Source code
* Live demonstrations where available

Projects are added and edited from `/admin`. Unsubmitted form input is kept in
`localStorage`, so a refresh, a rejected save or navigating away does not cost
you the form. See **Admin control plane** below.

---

## Admin control plane

Everything on the public site is edited at `/admin` and published as a commit to
this repository: identity, hero copy, about text, the terminal card, section
headings, technologies, current focus, and every project. Vercel rebuilds the site
from that commit, so there is no separate CMS, no database and no new hosting to
pay for.

### Writing prose

The four narrative fields on a case study (overview, problem, solution,
architecture) treat a blank line as a paragraph break and a single newline as a
line break. Rendering that text as raw HTML would collapse every blank line into
a single space, so typed structure would not reach the reader.
`components/Prose.tsx` splits the text into paragraphs instead, and sections are
displayed as cards with prose capped at a `62ch` reading measure.

### Editing and code changes at the same time

Admin saves write content commits to `main` directly, so a local branch and the
remote can move apart while you work. This repo is configured to rebase:

```bash
git config pull.rebase true       # replay local commits on top of remote ones
git config pull.autoStash true    # stash in-progress edits, rebase, restore
git config fetch.prune true       # drop deleted remote branches
```

The two sides do not overlap. Admin saves can only write the paths declared in
`lib/repo-paths.ts`: the project JSON files, the three site documents, and
uploads. Code changes touch neither, so a rebase applies without conflicts.

An admin save triggers a Vercel rebuild. Publishing while a build is still in
flight ships code that does not match the newest content, so wait for the build
to settle before saving again.

### Setup

**1. Add the secrets.** Copy `.env.example` to `.env.local` and fill it in.

```bash
cp .env.example .env.local
```

**2. Generate the admin password hash.** The password itself is never stored.

```bash
node scripts/hash-password.mjs "your password"
# ADMIN_PASSWORD_HASH=scrypt$8f3a...$b21c...
```

**3. Generate a session secret** used to sign the login cookie:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

**4. Create a GitHub token.** A **fine-grained personal access token** with
`Contents: write` on this repository only, so it grants no access to anything
else. That is what lets a save become a commit.

**5. Set the publishing variables** in `.env.local`, then run `npm run dev` and
open `/admin`.

On Vercel, add the same variables to the project's environment settings. The
admin settings page inside `/admin` shows which ones are present, so there is no
need to cross-reference this file against the dashboard.

### Required variables

| Variable | Purpose |
| --- | --- |
| `ADMIN_PASSWORD_HASH` | `scrypt$<saltHex>$<hashHex>`. The password for `/admin`. |
| `ADMIN_SESSION_SECRET` | Signs the session cookie. Rotating it signs you out. |
| `GITHUB_TOKEN` | Fine-grained token with `Contents: write` on this repo only. |
| `GITHUB_REPO_OWNER` | `saleke` |
| `GITHUB_REPO_NAME` | `portfolio` |
| `GITHUB_BRANCH` | Branch to commit to. Defaults to `main`. |

### Optional variables

| Variable | Purpose |
| --- | --- |
| `ADMIN_COMMIT_AUTHOR` | Commit author name. Defaults to the token owner. |
| `ADMIN_COMMIT_EMAIL` | Commit author email. |
| `NEXT_PUBLIC_CONTACT_EMAIL` | Shows the email channel on the site. |
| `NEXT_PUBLIC_CONTACT_PHONE` | Shows the phone channel on the site. |
| `NEXT_PUBLIC_CONTACT_GITHUB_URL` | Shows the GitHub channel. |
| `NEXT_PUBLIC_CONTACT_LINKEDIN_URL` | Shows the LinkedIn channel. |
| `NEXT_PUBLIC_SITE_URL` | Overrides the canonical origin. Production defaults to `https://saleke.is-a.dev`. |
| `VERCEL_ACCESS_TOKEN` | Optional read-only token for deployment status in the admin dashboard. |
| `VERCEL_PROJECT_ID` | Optional Vercel project identifier for deployment status. |
| `VERCEL_TEAM_ID` | Optional Vercel team identifier. |

Contact details are environment variables rather than admin-editable on
purpose: a phone number and a personal address should not live in a public
repository's history. A channel with no value is **omitted entirely**: the site
derives the list, so a dead `mailto:` or `tel:` link is not constructible.

> The `NEXT_PUBLIC_*` values are read while the site is **built**, because the
> public pages are prerendered. On Vercel that is automatic, since saving an
> environment variable triggers a rebuild. Locally you must re-run
> `npm run build` for a change to appear.

### How publishing works

1. The form posts to a **Server Action**, which validates every field with Zod.
2. The action fetches the current document from the branch head and merges only
   the fields that form owns.
3. The project JSON **and every new image go into a single commit** via the
   GitHub Git Data API, so a project can never reference an image that was never
   written. The commit names the branch head it read as its parent, so a save
   that races another one retries against the new head instead of failing.
4. Vercel sees the commit on the connected branch and redeploys.

**A save takes one to three minutes to appear.** That is the cost of using the
repository as the database, and the admin UI says so on every save rather than
implying the change is already live. The overview page lists recent commits so
you can see the deploy that followed.

### Rolling back

Because content is versioned like everything else, a revert is a revert:

```bash
git revert <sha>   # then push; Vercel redeploys
```

or revert the commit from the GitHub UI. The admin overview links each recent
commit on GitHub, where this can be done without touching a terminal.

### Security notes

* The session is a stateless HMAC-signed token, `httpOnly`, `Secure`,
  `SameSite=Lax`, scoped to `path=/admin`, expiring after 8 hours. There is no
  session store, so nothing to run and nothing that breaks on redeploy.
* **Every Server Action re-checks the session itself.** A Server Action is a
  public HTTP endpoint whose id is not a secret, so the page guard is
  convenience, not the boundary.
* Failed logins are counted in a signed cookie: five attempts per 15 minutes.
  This is deliberately labelled best-effort, since discarding cookies restores
  the budget. The real cost of brute force here is scrypt, which makes each
  attempt deliberately expensive.
* `/admin` is `noindex`, carries an `X-Robots-Tag` header, and is disallowed in
  `robots.txt`.
* Uploads are validated from their **magic bytes**, never the declared
  `Content-Type`. SVG is rejected outright: it is an XML document that can carry
  script, so serving one from the site's own origin is stored XSS.
* Images are resized and re-encoded to WebP in the browser before upload, which
  keeps every request under Vercel's function body limit.

---

## Content model

Content lives in `content/`, validated by Zod at build time. A malformed
document **fails `next build`** rather than shipping.

```text
content/
├── site.json           # identity, hero, about, terminal, section headings
├── technologies.json   # grouped technology lists
├── focus.json          # current direction and what it involves
└── projects/
    ├── ascii-art-web.json
    ├── franklucy-operations-platform.json
    ├── groupie-tracker.json
    ├── nexus.json
    ├── portfolio.json
    ├── school-website.json
    └── tenfo.json
```

The **filename is the slug**. `content/projects/portfolio.json` is served at
`/projects/portfolio`; renaming the file renames the URL.

Zod in `lib/content-schema.ts` is the single source of truth. Types are derived
from it, so the schema and the types cannot drift apart.

Check the content without a full build:

```bash
npm run content:check
```

---

## Running Locally

```bash
git clone https://github.com/saleke/portfolio.git
cd portfolio
npm install
npm run dev
```

Open <http://localhost:3000>. The admin is at <http://localhost:3000/admin>.

The public site works with no environment variables at all: the admin simply
reports that it is not configured. Nothing on the public pages depends on the
admin being set up.

## Scripts

| Command | Does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run content:check` | Validate `content/` against the schemas |
| `npm run test:e2e` | Build the production app and run Playwright browser tests |
| `node scripts/hash-password.mjs "…"` | Generate `ADMIN_PASSWORD_HASH` |

## Production Build

```bash
npm run build
npm run start
```

## Deployment

The project is configured for Vercel. Import the GitHub repository and deploy
with the default Next.js settings. Metadata defaults to the canonical production
origin, `https://saleke.is-a.dev`; `NEXT_PUBLIC_SITE_URL` is only needed when a
different domain should be canonical.

Set the admin and publishing variables from the table above in the project's
environment settings. Vercel redeploys on every push to the connected branch,
which is what makes an admin save go live.

Vercel Analytics and Speed Insights are included in the root layout. Enable the
corresponding products in the Vercel project dashboard to collect production
traffic and Core Web Vitals. The application also exposes optional deployment
status in the admin dashboard when the three Vercel variables are configured.

## Project Structure

```text
.
├── app/
│   ├── admin/              # the control plane
│   │   ├── login/          # outside the auth guard
│   │   ├── useDraft.ts     # preserves unsubmitted form input
│   │   └── (dashboard)/    # inside it
│   └── projects/[slug]/    # public case studies
├── components/
│   ├── admin/              # admin-only components
│   └── *.tsx               # public components, including Prose.tsx
├── content/                # all editable content
├── data/                   # env-backed config (contact channels, site URL)
├── lib/                    # schema, loaders, auth, GitHub, images
├── public/uploads/         # images published through the admin
├── scripts/                # hash-password, validate-content
├── .env.example
└── TODO.md                 # design decisions, defects found, limitations
```

## Status

Actively maintained and updated as I build and document new projects.

## Author

**Solomon Aleke (`saleke`)**

Software Developer in Training

GitHub: [@saleke](https://github.com/saleke)

---

Built with Next.js, React, TypeScript, Tailwind CSS, and Zod.
