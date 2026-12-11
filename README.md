# Coach Abdelalim

A bilingual coaching website for **كوتش عبدالعليم / Coach Abdelalim**, a bodybuilding specialist and personal trainer. The experience introduces the coach, explains online and in-person coaching, presents training media, and guides prospective clients to a free consultation over WhatsApp.

<p align="center">
  <img src="public/media/coach/coach-gym-daylight.jpg" alt="Coach Abdelalim in the gym" width="480" />
</p>

## Project at a glance

| | |
| --- | --- |
| **Audience** | People seeking structured bodybuilding and personal training support |
| **Languages** | Arabic (default, RTL) and English (LTR) |
| **Primary user journey** | Explore coaching → choose a goal or plan → start a WhatsApp consultation |
| **Application type** | Static-exported Next.js website |
| **Deployment target** | Cloudflare Pages |

## Experience and capabilities

- Complete Arabic and English routes with correct language and text direction.
- Responsive landing-page sections for the coach profile, coaching approach, plans, training technique, and contact.
- WhatsApp consultation links with localized, prefilled messages.
- Coach photography and a deadlift technique video served from the repository.
- Configurable coaching plans that can remain enquiry-led while prices and inclusions are being finalized.
- Transformation media controlled by explicit consent and enabled flags in the content configuration.
- Localized metadata, canonical and language-alternate links, Open Graph metadata, sitemap, and robots routes.
- Content validation checks required localized copy, contact details, and media before a production build.

## Technology and type

- **Next.js 16** App Router with static HTML export
- **React 19** and **TypeScript**
- **Tailwind CSS 4** and Lucide icons
- **Vitest**, Testing Library, and jsdom for the configured unit and component test suite
- Arabic typefaces: locally hosted **Thmanyah Sans** and **Thmanyah Serif Display**
- English typeface: locally hosted **IBM Plex Sans**
- Cloudflare Pages static output in `out/`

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

Arabic is served at `/` and English at `/en/`. The static website uses WhatsApp as its consultation path. Content and media are kept in typed modules so localized copy, coaching plans, and media declarations can be maintained centrally.

## Content and deployment

- WhatsApp number and social links are configured in `src/config/brand.ts`.
- Bilingual page content and coaching plans are maintained in `src/content/`, including `src/content/packages.ts`.
- Coach media and client-result consent flags are defined in `src/content/media.ts`.
- The canonical site URL is configured centrally and currently points to `https://abdelalim.pages.dev`.
- Cloudflare Pages serves the statically exported site; the production build output directory is `out/`.

For project scope and launch details, see [PROJECT_BRIEF.md](PROJECT_BRIEF.md), [PROJECT_READINESS.md](PROJECT_READINESS.md), and [TECHNICAL_IMPLEMENTATION_PLAN.md](TECHNICAL_IMPLEMENTATION_PLAN.md).
