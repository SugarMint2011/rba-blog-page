# ARCHIVED — Do Not Republish

**Status:** Archived
**Archived on:** 26 May 2026
**Reason:** One-off blog experiment, deprecated.

## What this project was

A hand-built static HTML blog post titled "Should You Fix Your
Home Loan Rate? What the RBA Rate Decision Means for Your
Mortgage", authored outside the SEOtune pipeline as an
experiment in 2026.

The post was published to mintmoney.com.au but never indexed
by Google (16 months, zero impressions, zero clicks). It also
contained five broken internal links because it bypassed the
WordPress theme's nav/footer system and hardcoded its own
markup.

## Why this is archived

1. The post was permanently trashed in WordPress on 26 May 2026.
2. A 301 redirect was configured via Yoast SEO Premium pointing
   the old URL to /blog/.
3. The hand-coded approach (static HTML pasted into a WordPress
   post) bypasses every system Mint Money has built — the
   SEOtune pipeline, the theme nav, breadcrumb schema, etc.
   Any future blog content should flow through SEOtune or the
   native WordPress blog system instead.

## What to do if you find this project later

DO NOT republish the index.html content to WordPress.
DO NOT use blog-template.html as a starting point for new posts
without first updating its hardcoded header/footer URLs.

If you want to publish a similar blog post in future:
- Use SEOtune for niche-targeted content (the
  /professional-home-loans/ template family is the model)
- OR use the native WordPress blog editor for general blog
  posts — the existing blog at /blog/ has 130+ posts that
  follow this pattern

## Known broken links (preserved for historical reference)

- href="/refinancing"           → target page does not exist
- href="/about"                  → should be /why-mint-money/
- href="/loan-calculators"       → target page does not exist
- href="/blog/category/interest-rates-strategy" → broken category URL
- BreadcrumbList JSON-LD schema also contains the broken
  category URL
