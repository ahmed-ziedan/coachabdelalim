# Coach Abdelalim

A bilingual coaching website for **كوتش عبدالعليم / Coach Abdelalim**, a bodybuilding specialist and personal trainer. The experience introduces the coach, explains the online and in-person coaching options, presents training media, and directs prospective clients to a free consultation over WhatsApp.

<p align="center">
  <img src="public/media/coach/coach-hero-cinematic.jpg" alt="Coach Abdelalim in a gym" width="720" />
</p>

## Project at a glance

| | |
| --- | --- |
| **Audience** | People seeking structured bodybuilding and personal training support |
| **Languages** | Arabic (default, RTL) and English (LTR) |
| **Primary user journey** | Explore coaching → choose a goal or plan → start a WhatsApp consultation |
| **Application type** | Static-exported Next.js website; no application database or account system |
| **Deployment target** | Cloudflare Pages |

The site is designed to make the coach, training approach, and next step clear on desktop and mobile. Business copy, localized content, plans, and media are maintained as typed data instead of being scattered through presentation components.

## Experience and capabilities

- Complete Arabic and English routes with correct language and text direction.
- Responsive landing-page sections for the coach profile, coaching approach, plans, training technique, and contact.
- WhatsApp consultation links with localized, prefilled messages.
- Coach photography and a deadlift technique video served from the repository.
- Configurable coaching plans that can remain enquiry-led while prices and inclusions are being finalized.
- Transformation media controlled by explicit consent and enabled flags in the content configuration.
- Local fonts, localized metadata, canonical and language-alternate links, Open Graph metadata, sitemap, and robots routes.
- Content validation that checks required localized copy, contact details, and media before a production build.

## Technology

- **Next.js 16** App Router with static HTML export
- **React 19** and **TypeScript**
- **Tailwind CSS 4** and Lucide icons
- **Vitest**, Testing Library, and jsdom for the configured unit and component test suite
- Cloudflare Pages build output in `out/`

## Architecture

```text
src/
├── app/          # Locale routes, layouts, metadata, global styles
├── components/   # Shared layout, landing sections, and UI primitives
├── config/       # Brand, locale, and site configuration
├── content/      # Bilingual page content, plans, and media declarations
├── lib/          # URL helpers, content validation, and shared logic
└── styles/       # Design tokens and styling
public/
└── media/        # Coach photos, training video, and consent-managed results
tests/            # Vitest tests
```

Arabic is served at `/` and English at `/en/`. Locale-specific page metadata and static links support the exported deployment. The WhatsApp CTA is the conversion path; the site does not collect leads through a custom backend.

## Run locally

### Requirements

- Node.js 20 or newer
- npm 10 or newer

### Install and start

```bash
npm install
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) for Arabic or [http://localhost:3000/en/](http://localhost:3000/en/) for English.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server with Turbopack |
| `npm run build` | Validate content and build the site |
| `npm run build:production` | Run strict production content validation and build |
| `npm run start` | Start the Next.js server |
| `npm run typecheck` | Run TypeScript checks |
| `npm run lint` | Run ESLint |
| `npm run test` | Run the Vitest suite |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run validate-content` | Check content and media readiness |

## Content and deployment configuration

- Update the WhatsApp number and social links in `src/config/brand.ts`. Store the number as digits only.
- Update localized site content in `src/content/`; plan data is in `src/content/packages.ts`.
- Declare coach media and consent status in `src/content/media.ts`. Client result media is displayed only when its configuration is enabled and marked approved.
- The current canonical site URL is `https://abdelalim.pages.dev`. Set `NEXT_PUBLIC_SITE_URL` when moving to a custom domain.
- Production builds export static files to `out/`. The Cloudflare Pages settings are: build command `npm run build:production`, output directory `out`, Node.js 20.

For the content and launch-input details, see [PROJECT_BRIEF.md](PROJECT_BRIEF.md), [PROJECT_READINESS.md](PROJECT_READINESS.md), and [TECHNICAL_IMPLEMENTATION_PLAN.md](TECHNICAL_IMPLEMENTATION_PLAN.md).
