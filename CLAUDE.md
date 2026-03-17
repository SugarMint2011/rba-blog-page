# Mint Money Blog System — Claude Code Context

## Project Overview

**What:** Reusable blog template system + completed RBA blog page for Mint Money's WordPress website
**Brand:** Mint Money — Sydney mortgage brokerage (ACL 389328, Credit Rep 470642)
**Author:** Johnny Sukkar, Principal Broker
**Output:** Single HTML files with embedded CSS/JS. Clean, semantic markup. WordPress-transplant friendly.
**Status:** V3 — Template system created March 2026. RBA blog is the reference implementation.

---

## File Structure

| File | Purpose |
|------|---------|
| `blog-template.html` | Reusable HTML template with `{{PLACEHOLDER}}` variables — DO NOT hardcode content here |
| `blog-config.txt` | Configuration file with all placeholder values (RBA blog as example) |
| `HOW-TO-CREATE-NEW-BLOG.md` | Step-by-step guide for creating new blogs, WP deployment, and GHL setup |
| `index.html` | Completed RBA blog page (reference implementation — DO NOT modify without explicit request) |
| `CLAUDE.md` | This file — project context for Claude Code |

---

## Strategic Context

Each blog page serves two purposes:

1. **Content asset (SEO/GEO):** Capture organic search traffic, be cited by AI engines, serve as a client resource
2. **Lead capture asset:** Convert readers into the GHL pipeline via a gated lead magnet download

Blog content is UNGATED (fully visible, fully crawlable). The lead magnet is GATED (email required). Funnel architecture: ToFU content (blog) → MoFU lead magnet (download) → BoFU conversion (consultation booking).

---

## Template System

### How It Works

1. Duplicate `blog-config.txt` for a new blog topic
2. Fill in all placeholder values
3. Use Claude Code to merge config values into `blog-template.html` → generates a new `index.html`
4. Deploy via WPCode snippet + WordPress page

### Template Placeholders (29 total)

**Core metadata:** `BLOG_TITLE`, `META_DESCRIPTION`, `META_KEYWORDS`, `CANONICAL_URL`

**Article display:** `ARTICLE_HEADLINE`, `ARTICLE_CONTENT`, `BREADCRUMB_SHORT_TITLE`, `ARTICLE_CATEGORY`, `BREADCRUMB_CATEGORY_SLUG`, `READING_TIME`, `TOC_ITEMS`

**Hero:** `HERO_IMAGE_URL`, `HERO_IMAGE_ALT`

**Author:** `AUTHOR_NAME`, `AUTHOR_INITIALS`, `AUTHOR_ROLE`, `AUTHOR_JOB_TITLE`

**Dates:** `PUBLISH_DATE`, `PUBLISH_DATE_ISO`

**Schema:** `SCHEMA_KEYWORDS`, `FAQ_SCHEMA_ITEMS`, `SOURCES_REFERENCES`

**Lead magnet:** `LEAD_MAGNET_TITLE`, `LEAD_MAGNET_DESCRIPTION`, `LEAD_MAGNET_BUTTON_TEXT`, `LEAD_MAGNET_PDF_URL` (config only — delivery via GHL email), `LEAD_MAGNET_SOURCE`, `LEAD_MAGNET_TAGS`, `LEAD_MAGNET_SLUG`

**Integration:** `GHL_WEBHOOK_URL`

### What's in the Template (structural, not content)

- All CSS (brand colours, typography, layout, responsive, print)
- Header with navigation
- Hero section with placeholder slots
- Three-column article layout (TOC sidebar / article / lead magnet sidebar)
- Lead magnet sidebar form (Location 1 — desktop sticky)
- Final CTA section
- Footer with nav columns, compliance disclaimers, social links
- All JavaScript (progress bar, FAQ accordion, TOC tracking, share buttons, lead magnet form submission, sidebar scroll behaviour)

### What Goes in ARTICLE_CONTENT (per-blog content)

The `{{ARTICLE_CONTENT}}` placeholder receives the full inner HTML of the `<article>` tag, including:
- Key takeaways callout
- TL;DR / Short Version callout
- All article sections with `<section id="...">` tags (must match TOC links)
- Mid-page CTA (Book a Free Strategy Session)
- Inline lead magnet form (Location 2 — placed ~40-50% through article)
- FAQ accordion
- Bottom share bar
- Bottom CTA box with lead magnet anchor link (`#lead-magnet-form`)

Use `index.html` as the structural reference for all component HTML patterns.

---

## Lead Magnet Architecture

Appears in THREE locations per blog page:

| Location | Where | Device | Notes |
|----------|-------|--------|-------|
| 1. Sticky sidebar | Right margin | Desktop only (>=1024px) | Template structural element. Uses `{{LEAD_MAGNET_TITLE}}` + `{{LEAD_MAGNET_DESCRIPTION}}` |
| 2. Inline form | Mid-article | All devices | Part of `{{ARTICLE_CONTENT}}`. Primary capture on mobile. |
| 3. Bottom CTA link | End of article | All devices | Anchor link scrolling to Location 2 |

### Form Specification
- **Fields:** First name + Email only — NO phone number
- **Submission:** Vanilla JS `fetch()` POST to GHL webhook (JSON payload)
- **Success state:** Form replaced in-place with confirmation message (no redirect)
- **Error state:** Inline validation, red border on invalid fields
- **Sync:** Success state syncs across all form instances via sessionStorage
- **PDF delivery:** Via GHL automated email — NOT auto-downloaded from page

### GHL Webhook Payload
```json
{
  "first_name": "{{first_name}}",
  "email": "{{email}}",
  "source": "{{LEAD_MAGNET_SOURCE}}",
  "tags": ["Tag1", "Tag2"],
  "lead_magnet": "{{LEAD_MAGNET_SLUG}}",
  "page_url": "{{current_page_url}}"
}
```

---

## Brand & Design

### Brand Colours
| Colour | Hex | Usage |
|--------|-----|-------|
| Primary Green | #95C11F | CTAs, accents, links, submit buttons |
| Dark Green | #3CAA36 | Callout borders, table headers |
| Heading Dark | #404041 | Bold headings, body text |
| Gray | #C6C6C6 | Secondary text, borders |
| Light BG | #F5F9F0 | Callout box backgrounds |

### Typography
- Headings: Poppins (600/700)
- Body: Inter (400/500/600)

### Internal Links
- Calculator → https://calculator.mintmoney.com.au/sydney
- Booking → https://www.mintmoney.com.au/contact-us/#book-your-consultation
- Privacy → https://www.mintmoney.com.au/privacy-policy

---

## SEO/GEO Requirements

### Schema Markup (JSON-LD) — per blog
1. **Article** — headline, author, dates, image, keywords
2. **FAQPage** — all FAQ Q&As (must match visible accordion)
3. **Organization** — Mint Money (static, in template)
4. **BreadcrumbList** — Home > Blog > Category > Article title

---

## Quality Bar

- [ ] Lighthouse Performance: 90+ / Accessibility: 95+
- [ ] Schema validates (FAQPage items match accordion)
- [ ] Lead magnet form submits correctly to GHL
- [ ] Sidebar form desktop only (>=1024px)
- [ ] Form success syncs across all form instances
- [ ] All responsive breakpoints (375px, 768px, 1024px, 1440px)
- [ ] CTAs → /contact-us/#book-your-consultation
- [ ] Print excludes forms and sidebar

## Red Lines

- Do NOT alter blog copy without explicit request
- Do NOT remove the ASIC/compliance disclaimer
- Do NOT gate the blog content — only the PDF is gated
- Do NOT use heavy JS frameworks
- Do NOT add phone number to the lead magnet form
- Do NOT auto-download the PDF — delivery via GHL email only
- Do NOT modify `blog-template.html` for blog-specific content — use placeholders
- Do NOT modify `index.html` (RBA blog) without explicit request — it's the reference implementation
- Author is Johnny SUKKAR — not Paker
