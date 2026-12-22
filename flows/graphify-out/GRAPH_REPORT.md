# Graph Report - flows  (2026-12-22)

## Corpus Check
- Corpus is ~6,498 words - fits in a single context window. You may not need a graph.

## Summary
- 21 nodes · 43 edges · 3 communities
- Extraction: 72% EXTRACTED · 26% INFERRED · 2% AMBIGUOUS · INFERRED: 11 edges (avg confidence: 0.68)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Migrated Flow Templates + Assets
- Welcome Flow + ESP Docs
- Abandoned Cart Social/Review

## God Nodes (most connected - your core abstractions)
1. `Welcome Email` - 4 edges
2. `Last Chance Email` - 4 edges
3. `Review Request Email` - 4 edges
4. `We Missed You Email` - 4 edges
5. `VIP Thank You Gift Email` - 4 edges
6. `Welcome Reminder Email` - 4 edges
7. `ShopLWCC Welcome Discount Code` - 3 edges
8. `Bestsellers Email` - 3 edges
9. `Abandoned Cart Reminder Email` - 3 edges
10. `Social Proof Email` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Welcome Email` --semantically_similar_to--> `Last Chance Email`  [INFERRED] [semantically similar]
  01-welcome/email-1-welcome.html → 02-abandoned-cart/email-3-last-chance.html
- `Welcome Reminder Email` --semantically_similar_to--> `Abandoned Cart Reminder Email`  [INFERRED] [semantically similar]
  01-welcome/email-3-reminder.html → 02-abandoned-cart/email-1-reminder.html
- `Social Proof Email` --semantically_similar_to--> `Review Request Email`  [INFERRED] [semantically similar]
  02-abandoned-cart/email-2-social-proof.html → 03-post-purchase/email-2-review-request.html
- `Last Chance Email` --semantically_similar_to--> `Final Offer Email`  [INFERRED] [semantically similar]
  02-abandoned-cart/email-3-last-chance.html → 04-win-back/email-2-final-offer.html
- `We Missed You Email` --semantically_similar_to--> `VIP Thank You Gift Email`  [INFERRED] [semantically similar]
  04-win-back/email-1-we-missed-you.html → 05-vip-loyalty/email-1-thank-you-gift.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Welcome Flow Shared Discount Code Sequence** — 01_welcome_email_1_welcome_welcome_email, 01_welcome_email_2_bestsellers_bestsellers_email, 01_welcome_email_3_reminder_reminder_email [EXTRACTED 1.00]
- **footer-icon.png shared across all 10 migrated templates** — 02_abandoned_cart_email_1_reminder_abandoned_cart_reminder_email, 02_abandoned_cart_email_2_social_proof_social_proof_email, 02_abandoned_cart_email_3_last_chance_last_chance_email, 03_post_purchase_email_1_thank_you_thank_you_email, 03_post_purchase_email_2_review_request_review_request_email, 04_win_back_email_1_we_missed_you_we_missed_you_email, 04_win_back_email_2_final_offer_final_offer_email, 05_vip_loyalty_email_1_thank_you_gift_vip_thank_you_gift_email, 05_vip_loyalty_email_2_early_access_early_access_email, 01_welcome_email_3_reminder_reminder_email, readme_footer_icon_image [EXTRACTED 1.00]
- **hero-badge.png shared by thank-you, we-missed-you, and VIP thank-you-gift emails** — 03_post_purchase_email_1_thank_you_thank_you_email, 04_win_back_email_1_we_missed_you_we_missed_you_email, 05_vip_loyalty_email_1_thank_you_gift_vip_thank_you_gift_email, readme_hero_badge_image [EXTRACTED 1.00]

## Communities (3 total, 0 thin omitted)

### Community 0 - "Migrated Flow Templates + Assets"
Cohesion: 0.49
Nodes (9): Welcome Reminder Email, Abandoned Cart Reminder Email, Post-Purchase Thank You Email, We Missed You Email, VIP Thank You Gift Email, Early Access Email, Email Flows — Assets and Testing (README), email/footer-icon.png (footer icon asset) (+1 more)

### Community 1 - "Welcome Flow + ESP Docs"
Cohesion: 0.32
Nodes (8): ShopLWCC Welcome Discount Code, Welcome Email, Bestsellers Email, Last Chance Email, Final Offer Email, ASSET_BASE_URL Template Variable, Klaviyo Import Testing Checklist, Unsubscribe & Manage Preferences Placeholders

### Community 2 - "Abandoned Cart Social/Review"
Cohesion: 0.67
Nodes (3): Social Proof Email, event.Items.0.ProductName Template Variable, Review Request Email

## Ambiguous Edges - Review These
- `event.Items.0.ProductName Template Variable` → `Klaviyo Import Testing Checklist`  [AMBIGUOUS]
  README.md · relation: conceptually_related_to

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Email Flows — Assets and Testing (README)` connect `Migrated Flow Templates + Assets` to `Welcome Flow + ESP Docs`, `Abandoned Cart Social/Review`?**
  _High betweenness centrality (0.343) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `Email Flows — Assets and Testing (README)` (e.g. with `Abandoned Cart Reminder Email` and `Social Proof Email`) actually correct?**
  _`Email Flows — Assets and Testing (README)` has 6 INFERRED edges - model-reasoned connections that need verification._
- **Why does `email/footer-icon.png (footer icon asset)` connect `Migrated Flow Templates + Assets` to `Welcome Flow + ESP Docs`, `Abandoned Cart Social/Review`?**
  _High betweenness centrality (0.269) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `Last Chance Email` (e.g. with `Welcome Email` and `Final Offer Email`) actually correct?**
  _`Last Chance Email` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Why does `Last Chance Email` connect `Welcome Flow + ESP Docs` to `Migrated Flow Templates + Assets`?**
  _High betweenness centrality (0.182) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `event.Items.0.ProductName Template Variable` and `Klaviyo Import Testing Checklist`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._