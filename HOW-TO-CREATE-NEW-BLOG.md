> ⚠️ **PROJECT ARCHIVED 26 May 2026 — see ARCHIVED.md**

# How to Create a New Blog Post from the Template

This guide walks you through creating a new Mint Money blog page using the reusable template system.

---

## Overview

The template system has three files:

| File | Purpose |
|------|---------|
| `blog-template.html` | The HTML template with `{{PLACEHOLDER}}` variables |
| `blog-config.txt` | Configuration file with all variable values |
| `index.html` | The RBA blog (reference example of a completed blog) |

---

## Step 1: Prepare Your Configuration

1. **Duplicate the config file:**
   ```
   cp blog-config.txt blog-config-[your-topic].txt
   ```
   Example: `blog-config-first-home-buyer-guide.txt`

2. **Fill in every field** in your new config file. Here's what each field means:

### Core Page Metadata

| Field | Description | Example |
|-------|-------------|---------|
| `BLOG_TITLE` | Page title (appears in browser tab, search results). Keep under 60 characters ideally. | `First Home Buyer Guide 2026: Everything You Need to Know` |
| `META_DESCRIPTION` | SEO description (appears in search results). 150-160 characters max. | `A complete guide to buying your first home in Australia in 2026...` |
| `META_KEYWORDS` | Comma-separated SEO keywords | `first home buyer, FHB guide 2026, first home guarantee...` |
| `CANONICAL_URL` | Full URL where this page will live on mintmoney.com.au | `https://mintmoney.com.au/blog/first-home-buyer-guide-2026` |

### Article Display

| Field | Description | Example |
|-------|-------------|---------|
| `ARTICLE_HEADLINE` | The H1 heading displayed on the page (can be longer than BLOG_TITLE) | `First Home Buyer Guide 2026: Everything You Need to Know Before You Buy` |
| `BREADCRUMB_SHORT_TITLE` | Short version for the breadcrumb trail | `First Home Buyer Guide` |
| `ARTICLE_CATEGORY` | Blog category name | `First Home Buyers` |
| `BREADCRUMB_CATEGORY_SLUG` | URL-safe version of the category | `first-home-buyers` |
| `READING_TIME` | Estimated reading time in minutes | `12` |

### Hero Image

| Field | Description | Example |
|-------|-------------|---------|
| `HERO_IMAGE_URL` | Full URL to the hero image (upload to WP Media first) | `https://www.mintmoney.com.au/wp-content/uploads/2026/04/fhb-hero.jpeg` |
| `HERO_IMAGE_ALT` | Descriptive alt text for accessibility and SEO | `Young couple receiving house keys from real estate agent` |

### Author

| Field | Description | Example |
|-------|-------------|---------|
| `AUTHOR_NAME` | Full name of the author | `Johnny Sukkar` |
| `AUTHOR_INITIALS` | Two-letter initials for the avatar circle | `JS` |
| `AUTHOR_ROLE` | Author's title/role line | `Principal Broker, Mint Money \| ACL 389328` |
| `AUTHOR_JOB_TITLE` | Job title for schema markup | `Principal Broker` |

### Dates

| Field | Description | Example |
|-------|-------------|---------|
| `PUBLISH_DATE` | Human-readable date | `April 2026` |
| `PUBLISH_DATE_ISO` | ISO format date for schema | `2026-04-15` |

### Schema Keywords

| Field | Description | Example |
|-------|-------------|---------|
| `SCHEMA_KEYWORDS` | JSON-formatted keyword list for Article schema | `"first home buyer", "FHB guide", "home buying 2026"` |

### Lead Magnet

| Field | Description | Example |
|-------|-------------|---------|
| `LEAD_MAGNET_TITLE` | Title of the downloadable guide | `The First Home Buyer Checklist` |
| `LEAD_MAGNET_DESCRIPTION` | Short description for the sidebar CTA | `Free checklist, straight to your inbox.` |
| `LEAD_MAGNET_BUTTON_TEXT` | Submit button label | `Send Me the Free Checklist` |
| `LEAD_MAGNET_PDF_URL` | Direct URL to the PDF (for GHL email delivery) | `https://www.mintmoney.com.au/wp-content/.../fhb-checklist.pdf` |
| `LEAD_MAGNET_SOURCE` | Tracking source identifier for GHL | `fhb-blog-lead-magnet` |
| `LEAD_MAGNET_TAGS` | GHL contact tags (JS array format) | `'FHB-Blog-Lead-Magnet', 'FHB-Checklist'` |
| `LEAD_MAGNET_SLUG` | Short slug identifier | `fhb-checklist` |

### GHL Webhook

| Field | Description | Example |
|-------|-------------|---------|
| `GHL_WEBHOOK_URL` | Full GoHighLevel inbound webhook URL | `https://services.leadconnectorhq.com/hooks/.../webhook-trigger/...` |

### Multi-line Content

These are too large for the config file. Prepare them as described below:

| Field | Description | How to Prepare |
|-------|-------------|----------------|
| `TOC_ITEMS` | Table of contents HTML list items | Write `<li><a href="#section-id" class="toc-link">Section Title</a></li>` for each section |
| `ARTICLE_CONTENT` | Full article body HTML | Write all sections, callouts, tables, FAQ accordion, inline lead magnet form, mid-page CTA, and bottom CTA as HTML. Use `index.html` as a reference for the structure and CSS classes. |
| `FAQ_SCHEMA_ITEMS` | JSON-LD FAQ items | Write Question/Answer JSON objects matching your FAQ accordion content |
| `SOURCES_REFERENCES` | Source citations as `<li>` elements | Write ordered list items with links to sources |

---

## Step 2: Write Your Article Content

Use the existing `index.html` as a structural reference. Your article content should include:

1. **Key Takeaways callout** (optional but recommended)
2. **Short Version / TL;DR callout** (optional but recommended)
3. **Article sections** with `<section id="...">` tags matching your TOC links
4. **Mid-page CTA** (Book a Free Strategy Session)
5. **Inline lead magnet form** (Location 2 — placed mid-article)
6. **FAQ accordion** with matching IDs
7. **Bottom share bar**
8. **Bottom CTA box** with lead magnet anchor link

### Inline Lead Magnet Form Template

Copy this HTML block and place it at the desired position in your article content (typically 40-50% through):

```html
<!-- ===================== LEAD MAGNET: IN-CONTENT FORM (Location 2) ===================== -->
<div class="lm-inline" id="lead-magnet-form">
  <div class="lm-inline-inner">
    <div class="lm-inline-content">
      <div class="lm-inline-icon" aria-hidden="true">
        <svg width="56" height="64" viewBox="0 0 56 64" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="4" y="2" width="48" height="60" rx="4" stroke="#3CAA36" stroke-width="2.5" fill="#F5F9F0"/>
          <rect x="12" y="12" width="32" height="3" rx="1.5" fill="#3CAA36"/>
          <rect x="12" y="20" width="28" height="2" rx="1" fill="#C6C6C6"/>
          <rect x="12" y="26" width="30" height="2" rx="1" fill="#C6C6C6"/>
          <rect x="12" y="32" width="24" height="2" rx="1" fill="#C6C6C6"/>
          <rect x="12" y="38" width="26" height="2" rx="1" fill="#C6C6C6"/>
          <circle cx="42" cy="50" r="10" fill="#95C11F"/>
          <path d="M38 50 L41 53 L46 47" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <div class="lm-inline-text">
        <h3 class="lm-inline-title">YOUR LEAD MAGNET TITLE HERE</h3>
        <ul class="lm-inline-bullets">
          <li>Bullet point 1 describing what's inside</li>
          <li>Bullet point 2 describing what's inside</li>
          <li>Bullet point 3 describing what's inside</li>
        </ul>
      </div>
    </div>

    <form class="lm-form lm-form-inline" novalidate aria-label="Download free guide">
      <div class="lm-form-row">
        <div class="lm-field-group">
          <label for="lm-inline-name" class="lm-label">First Name</label>
          <input type="text" id="lm-inline-name" name="first_name" class="lm-input" placeholder="First name" required autocomplete="given-name">
          <span class="lm-error" role="alert" aria-live="polite"></span>
        </div>
        <div class="lm-field-group">
          <label for="lm-inline-email" class="lm-label">Email</label>
          <input type="email" id="lm-inline-email" name="email" class="lm-input" placeholder="you@example.com" required autocomplete="email">
          <span class="lm-error" role="alert" aria-live="polite"></span>
        </div>
        <button type="submit" class="lm-submit">YOUR BUTTON TEXT HERE</button>
      </div>
      <p class="lm-privacy">We respect your privacy. Unsubscribe anytime. <a href="https://www.mintmoney.com.au/privacy-policy" target="_blank" rel="noopener">Privacy Policy</a></p>
    </form>

    <div class="lm-success" hidden aria-live="polite">
      <svg class="lm-success-icon" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#3CAA36" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
      <p><strong>Check your inbox!</strong> Your guide is on its way.</p>
      <p>While you wait &mdash; <a href="https://www.mintmoney.com.au/contact-us/#book-your-consultation" class="lm-success-link">book a free strategy session &rarr;</a></p>
    </div>
  </div>
</div>
```

### Bottom CTA Box Template

Place this at the end of your article content:

```html
<!-- ===================== BOTTOM SHARE BAR ===================== -->
<div class="share-bar-bottom">
  <span class="share-label">Share this article:</span>
  <!-- Copy the share buttons from index.html -->
</div>

<!-- ===================== ARTICLE CTA BOX ===================== -->
<section aria-label="Call to action">
  <div class="callout" style="border-left-color: var(--mint-green); padding: 2rem;">
    <h3 style="margin-top: 0; color: var(--mint-green-dark);">Not Sure What's Right for You?</h3>
    <p>YOUR CTA COPY HERE</p>
    <div style="display: flex; flex-wrap: wrap; gap: 0.75rem; margin-top: 1.25rem;">
      <a href="https://www.mintmoney.com.au/contact-us/#book-your-consultation" class="btn btn-primary">Book a Free Strategy Session</a>
      <a href="https://calculator.mintmoney.com.au/sydney" class="btn btn-outline">Check Your Borrowing Capacity</a>
    </div>
    <p class="lm-bottom-cta-line">Or download our free guide: <a href="#lead-magnet-form" class="lm-bottom-cta-link">YOUR LEAD MAGNET TITLE</a></p>
  </div>
</section>
```

---

## Step 3: Generate the Blog Page with Claude Code

1. Open Claude Code in the `rba-blog-page` directory
2. Give Claude this prompt:

```
Read blog-template.html and blog-config-[your-topic].txt.
Generate a new file called [your-topic]/index.html by replacing
all {{PLACEHOLDER}} values in the template with the corresponding
values from the config file.

For multi-line content (ARTICLE_CONTENT, TOC_ITEMS, FAQ_SCHEMA_ITEMS,
SOURCES_REFERENCES), I'll paste the HTML below:

[Paste your article content HTML here]
[Paste your TOC items here]
[Paste your FAQ schema JSON here]
[Paste your sources HTML here]
```

3. Claude will generate the complete `index.html` file
4. Review the output in a browser before deploying

---

## Step 4: WordPress Deployment Checklist

Complete these steps in order:

### 4a. Upload Assets to WordPress

- [ ] Upload hero image to WP Media Library (note the URL)
- [ ] Upload lead magnet PDF to WP Media Library (note the URL)
- [ ] Update config file with the actual WP media URLs

### 4b. Create WPCode Snippet

- [ ] Go to **WPCode > Add Snippet** in WordPress admin
- [ ] Choose **Custom HTML** snippet type
- [ ] Name it: `Blog - [Your Blog Title]`
- [ ] Paste the entire generated `index.html` content
- [ ] Set insertion method: **Shortcode**
- [ ] Note the shortcode (e.g., `[wpcode id="123"]`)
- [ ] Activate the snippet

### 4c. Create WordPress Page

- [ ] Go to **Pages > Add New**
- [ ] Set the page title (same as `BLOG_TITLE`)
- [ ] Set the URL slug to match your `CANONICAL_URL` path
- [ ] Select the **Blank Canvas** or **Full Width** page template (no header/footer from theme)
- [ ] Paste the WPCode shortcode into the page content
- [ ] Set the page to **Published**
- [ ] Verify the canonical URL matches what's in the template

### 4d. Create Blog Hub Entry

- [ ] Go to **Posts > Add New** (or edit the Blog hub page)
- [ ] Add a new entry/card for this blog post with:
  - Featured image (same hero image)
  - Title
  - Excerpt (use meta description)
  - Link to the new page URL
- [ ] Publish the post

### 4e. Clear Caches

- [ ] Flush **SiteGround Dynamic Cache** (SG Optimizer > Purge)
- [ ] Flush **SiteGround CDN** if active
- [ ] Clear any other caching plugins (WP Rocket, etc.)
- [ ] Test the live page in an incognito browser window

### 4f. Post-Deployment Verification

- [ ] Page loads correctly on desktop, tablet, and mobile
- [ ] Lead magnet forms display correctly (sidebar on desktop, inline on all devices)
- [ ] Form submission works (test with a real email)
- [ ] FAQ accordion opens and closes
- [ ] Table of contents links scroll to correct sections
- [ ] Social share buttons work
- [ ] Schema markup validates (use Google Rich Results Test)
- [ ] All internal links work (calculator, booking page, privacy policy)
- [ ] Run Lighthouse audit: Performance 90+, Accessibility 95+

---

## Step 5: GoHighLevel (GHL) Setup Checklist

### 5a. Create the Inbound Webhook

- [ ] Go to **GHL > Automation > Workflows > Create Workflow**
- [ ] Name it: `Blog Lead Magnet - [Your Blog Title]`
- [ ] Add trigger: **Inbound Webhook**
- [ ] Copy the webhook URL
- [ ] Update the `GHL_WEBHOOK_URL` in your config file and regenerate the HTML

### 5b. Configure the Workflow

- [ ] Add action: **Create/Update Contact**
  - Map `first_name` to First Name
  - Map `email` to Email
  - Map `source` to Source field
- [ ] Add action: **Add Tags**
  - Add the tags from `LEAD_MAGNET_TAGS`
- [ ] Add action: **Send Email**
  - Subject: `Your free guide: [Lead Magnet Title]`
  - Body: Welcome message with PDF download link (`LEAD_MAGNET_PDF_URL`)
  - From: Mint Money notifications
- [ ] (Optional) Add action: **Wait** (2 days) then **Send Follow-up Email**
  - Offer a free consultation booking
- [ ] (Optional) Add to **Nurture Sequence**
  - Enroll contact in an existing email sequence

### 5c. Test and Publish

- [ ] Test the webhook with a test submission from the blog page
- [ ] Verify the contact is created in GHL with correct tags
- [ ] Verify the email is received with the PDF link
- [ ] **Publish the workflow** (workflows are paused by default)

---

## Quick Reference: File Structure

```
rba-blog-page/
  blog-template.html          # Reusable template (do not edit directly)
  blog-config.txt             # Example config (RBA blog values)
  blog-config-[topic].txt     # Your new blog config
  index.html                  # RBA blog (completed reference)
  HOW-TO-CREATE-NEW-BLOG.md   # This file
```

## Tips

- **Always test locally first.** Open the generated HTML file in a browser before deploying.
- **Use index.html as your structural reference** for article content, callout boxes, tables, FAQ accordion, and other components.
- **Keep the lead magnet form ID as `lead-magnet-form`** so the bottom CTA anchor link works.
- **Match your TOC `href` values to your section `id` values** exactly.
- **FAQ accordion IDs** must follow the pattern `faq-1`, `faq-2`, etc., with matching `aria-controls`.
- **The sidebar lead magnet** uses the `{{LEAD_MAGNET_TITLE}}` and `{{LEAD_MAGNET_DESCRIPTION}}` from the template. The inline lead magnet title and bullets are part of your `ARTICLE_CONTENT`.
