# Graph Report - flows  (2026-12-21)

## Corpus Check
- Corpus is ~6,358 words - fits in a single context window. You may not need a graph.

## Summary
- 18 nodes · 19 edges · 6 communities (3 shown, 3 thin omitted)
- Extraction: 79% EXTRACTED · 16% INFERRED · 5% AMBIGUOUS · INFERRED: 3 edges (avg confidence: 0.68)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Legacy Base64 Image Emails
- Welcome Flow + ESP Placeholders
- Post-Purchase + Migration Docs
- Abandoned Cart Reminder
- Post-Purchase Thank You
- VIP Early Access

## God Nodes (most connected - your core abstractions)
1. `Embedded Base64 Images (Legacy Pattern)` - 6 edges
2. `Welcome Email` - 4 edges
3. `ASSET_BASE_URL Template Variable` - 4 edges
4. `Bestsellers Email` - 3 edges
5. `Abandoned Cart Last Chance Email` - 3 edges
6. `ShopLWCC Welcome Discount Code` - 3 edges
7. `Welcome Code Reminder Email` - 2 edges
8. `Win-Back Final Offer Email` - 2 edges
9. `VIP Thank You Gift Email` - 2 edges
10. `Klaviyo Import Testing Checklist` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Welcome Email` --semantically_similar_to--> `Abandoned Cart Last Chance Email`  [INFERRED] [semantically similar]
  01-welcome/email-1-welcome.html → 02-abandoned-cart/email-3-last-chance.html
- `Abandoned Cart Last Chance Email` --semantically_similar_to--> `Win-Back Final Offer Email`  [INFERRED] [semantically similar]
  02-abandoned-cart/email-3-last-chance.html → 04-win-back/email-2-final-offer.html
- `VIP Thank You Gift Email` --semantically_similar_to--> `Win-Back We Missed You Email`  [INFERRED] [semantically similar]
  05-vip-loyalty/email-1-thank-you-gift.html → 04-win-back/email-1-we-missed-you.html
- `event.Items.0.ProductName Template Variable` --conceptually_related_to--> `Klaviyo Import Testing Checklist`  [AMBIGUOUS]
  03-post-purchase/email-2-review-request.html → README.md
- `Welcome Email` --references--> `ASSET_BASE_URL Template Variable`  [EXTRACTED]
  01-welcome/email-1-welcome.html → README.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Welcome Flow Shared Discount Code Sequence** — 01_welcome_email_1_welcome_welcome_email, 01_welcome_email_2_bestsellers_bestsellers_email, 01_welcome_email_3_reminder_reminder_email [EXTRACTED 1.00]
- **Un-migrated Embedded-Image Email Cohort** — 01_welcome_email_3_reminder_reminder_email, 02_abandoned_cart_email_2_social_proof_social_proof_email, 02_abandoned_cart_email_3_last_chance_last_chance_email, 04_win_back_email_2_final_offer_final_offer_email, 05_vip_loyalty_email_1_thank_you_gift_vip_thank_you_gift_email [EXTRACTED 1.00]

## Communities (6 total, 3 thin omitted)

### Community 0 - "Legacy Base64 Image Emails"
Cohesion: 0.40
Nodes (6): Embedded Base64 Images (Legacy Pattern), Abandoned Cart Social Proof Email, Abandoned Cart Last Chance Email, Win-Back We Missed You Email, Win-Back Final Offer Email, VIP Thank You Gift Email

### Community 1 - "Welcome Flow + ESP Placeholders"
Cohesion: 0.50
Nodes (5): ShopLWCC Welcome Discount Code, Welcome Email, Bestsellers Email, Welcome Code Reminder Email, Unsubscribe & Manage Preferences Placeholders

### Community 2 - "Post-Purchase + Migration Docs"
Cohesion: 0.50
Nodes (4): event.Items.0.ProductName Template Variable, Post-Purchase Review Request Email, ASSET_BASE_URL Template Variable, Klaviyo Import Testing Checklist

## Ambiguous Edges - Review These
- `Klaviyo Import Testing Checklist` → `event.Items.0.ProductName Template Variable`  [AMBIGUOUS]
  README.md · relation: conceptually_related_to

## Knowledge Gaps
- **6 isolated node(s):** `Thank You Email`, `Abandoned Cart Reminder Email`, `Abandoned Cart Social Proof Email`, `Post-Purchase Review Request Email`, `Win-Back We Missed You Email` (+1 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 6 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Embedded Base64 Images (Legacy Pattern)` connect `Legacy Base64 Image Emails` to `Welcome Flow + ESP Placeholders`, `Post-Purchase + Migration Docs`?**
  _High betweenness centrality (0.358) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Abandoned Cart Last Chance Email` (e.g. with `Welcome Email` and `Win-Back Final Offer Email`) actually correct?**
  _`Abandoned Cart Last Chance Email` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Thank You Email`, `Abandoned Cart Reminder Email`, `Abandoned Cart Social Proof Email` to the rest of the system?**
  _6 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `ASSET_BASE_URL Template Variable` connect `Post-Purchase + Migration Docs` to `Legacy Base64 Image Emails`, `Welcome Flow + ESP Placeholders`?**
  _High betweenness centrality (0.320) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Klaviyo Import Testing Checklist` and `event.Items.0.ProductName Template Variable`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._