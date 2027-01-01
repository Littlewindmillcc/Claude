# Email flows — assets and testing

This README documents the image placeholders used across all the flow templates (welcome, abandoned-cart, post-purchase, win-back, VIP loyalty) and provides a short testing checklist for importing these templates into Klaviyo (or another ESP).

Required template variables

- `organization.unsubscribe_link` — unsubscribe link placeholder used in the templates. Confirm this matches your Klaviyo variable (or replace with the correct Klaviyo variable).
- `organization.manage_preferences` — manage preferences link placeholder. Confirm or replace to match your ESP.

(`ASSET_BASE_URL` is no longer used — every image is hardcoded to its live Shopify CDN URL. See below if you move hosts and need it again.)

Placeholder → original image mapping

All image references in every template are now live on Shopify's CDN (Content → Files) and hardcoded directly — no template uses `{{ ASSET_BASE_URL }}` any more:

- `email/header-bg.png` — decorative header background used in the top section (CSS background-image). Shared by every template. **Live:** `https://cdn.shopify.com/s/files/1/2077/4009/files/header-bg.png?v=1798372904`
- `email/header-logo.png` — the logo image shown in the header. Shared by every template (each template sets its own `width` on the `<img>` tag). **Live:** `https://cdn.shopify.com/s/files/1/2077/4009/files/header-logo_19674424-0fbf-4f97-841e-b198c9b56ec2.png?v=1798601775`
- `email/footer-icon.png` — smaller decorative footer icon (24×22) used in 10 templates (abandoned-cart, post-purchase, win-back, VIP loyalty, and the welcome reminder email), **and** reused as the welcome and bestsellers emails' footer image (see note below). **Live:** `https://cdn.shopify.com/s/files/1/2077/4009/files/footer-icon.png?v=1798601808`
- `email/hero-badge.png` — shared feature/badge image (150px) used in the post-purchase thank-you, win-back "we missed you", and VIP thank-you-gift emails, **and** reused as the welcome email's hero image (see note below). **Live:** `https://cdn.shopify.com/s/files/1/2077/4009/files/hero-badge.png?v=1798601839`

**Note on the welcome and bestsellers emails:** earlier drafts of this README listed separate `hero-welcome.png`, `hero-bestsellers.png`, and `footer-decor.png` placeholders, implying these two emails had their own unique hero/footer artwork. They never did — checked against every commit in git history, these two templates always embedded the exact same `hero-badge.png` / `footer-icon.png` bytes as every other template. Those names were introduced during an earlier migration and the distinct artwork they imply was never created. If you want a unique hero image for the welcome and/or bestsellers emails, design one and swap the `<img src="...">` in `01-welcome/email-1-welcome.html` (hero) and `01-welcome/email-2-bestsellers.html` / `email-1-welcome.html` (footer) to point at it.

The optional product-thumbnail placeholders below are unused by any template today (the bestsellers layout uses colored blocks instead) and have never had corresponding images:

- `email/product-1.png`, `email/product-2.png`, `email/product-3.png` — product imagery for the bestsellers layout, if you want product thumbnails instead of colored blocks. **Not created; optional.**

If you move image hosting off Shopify later

Every `src`/`background-image` in these templates is now a hardcoded `https://cdn.shopify.com/...` URL (Option B below). To move to a different CDN, either find-and-replace each hardcoded URL directly, or reintroduce `{{ ASSET_BASE_URL }}`:

```
{% assign ASSET_BASE_URL = "https://cdn.yourdomain.com" %}
```

Testing checklist (before sending to customers)

1. Asset availability
   - Upload images to your CDN and confirm each placeholder URL returns 200 and serves over HTTPS.
2. Seed tests
   - Send test emails to seed inboxes: Gmail (web & Android), Apple Mail (iOS & macOS), Outlook (desktop & web).
3. Size & deliverability
   - Check total HTML size (aim for <150 KB; avoid >250 KB). Run a deliverability/spam test (Mail-Tester, GlockApps, or your ESP’s built-in checks).
4. Links and tracking
   - Verify CTA links, unsubscribe & manage preferences links. Add UTM campaign parameters if desired.
5. Accessibility
   - Confirm meaningful `alt` text for images and check color contrast (WCAG) for key CTA buttons and text.
6. Client-specific checks
   - Verify background images and rounded buttons in Outlook desktop (mso), and dark-mode rendering on iOS/Gmail.
7. Linting
   - Run the HTML through a pre-send linter (Premailer, Juice) to inline critical styles and confirm compatibility.

Notes & recommendations

- Prefer a reliable CDN (S3 + CloudFront, Cloudflare, Imgix) and serve assets over HTTPS.
- Do not include tracking pixels as image files — use your ESP's built-in open/click tracking.
- Keep images optimized for web (use compressed PNG/JPEG/WebP where supported) and set sensible dimensions so email clients can render properly.
