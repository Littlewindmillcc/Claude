# Graph Report - flows  (2026-12-21)

## Corpus Check
- Corpus is ~5,777 words - fits in a single context window. You may not need a graph.

## Summary
- 12 nodes · 11 edges · 3 communities (2 shown, 1 thin omitted)
- Extraction: 18% EXTRACTED · 82% INFERRED · 0% AMBIGUOUS · INFERRED: 9 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Welcome & Abandoned Cart Flows
- Win-Back & VIP Loyalty Flows
- Post-Purchase Flow

## God Nodes (most connected - your core abstractions)

## Surprising Connections (you probably didn't know these)
- `Reminder Email` --semantically_similar_to--> `Last Chance Email`  [INFERRED] [semantically similar]
  01-welcome/email-3-reminder.html → 02-abandoned-cart/email-3-last-chance.html
- `Final Offer Email` --semantically_similar_to--> `VIP Thank You Gift Email`  [INFERRED] [semantically similar]
  04-win-back/email-2-final-offer.html → 05-vip-loyalty/email-1-thank-you-gift.html
- `Welcome Email` --shares_data_with--> `Abandoned Cart Reminder Email`  [EXTRACTED]
  01-welcome/email-1-welcome.html → 02-abandoned-cart/email-1-reminder.html
- `We Missed You Email` --shares_data_with--> `VIP Thank You Gift Email`  [EXTRACTED]
  04-win-back/email-1-we-missed-you.html → 05-vip-loyalty/email-1-thank-you-gift.html
- `Welcome Email` --conceptually_related_to--> `Bestsellers Email`  [INFERRED]
  01-welcome/email-1-welcome.html → 01-welcome/email-2-bestsellers.html

## Hyperedges (group relationships)
- **Welcome Email Flow Sequence** — 01_welcome_email_1_welcome_welcome_email, 01_welcome_email_2_bestsellers_bestsellers_email, 01_welcome_email_3_reminder_reminder_email [INFERRED 0.85]
- **Abandoned Cart Email Flow Sequence** — 02_abandoned_cart_email_1_reminder_abandoned_cart_reminder_email, 02_abandoned_cart_email_2_social_proof_social_proof_email, 02_abandoned_cart_email_3_last_chance_last_chance_email [INFERRED 0.85]
- **Percentage Discount Incentive Pattern** — 01_welcome_email_3_reminder_reminder_email, 02_abandoned_cart_email_3_last_chance_last_chance_email, 04_win_back_email_2_final_offer_final_offer_email, 05_vip_loyalty_email_1_thank_you_gift_vip_thank_you_gift_email [INFERRED 0.75]

## Communities (3 total, 1 thin omitted)

### Community 0 - "Welcome & Abandoned Cart Flows"
Cohesion: 0.40
Nodes (6): Welcome Email, Bestsellers Email, Reminder Email, Abandoned Cart Reminder Email, Social Proof Email, Last Chance Email

### Community 1 - "Win-Back & VIP Loyalty Flows"
Cohesion: 0.67
Nodes (4): We Missed You Email, Final Offer Email, VIP Thank You Gift Email, Early Access Email

## Knowledge Gaps
- **3 isolated node(s):** `Thank You Email`, `Review Request Email`, `Early Access Email`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 3 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Are the 2 inferred relationships involving `VIP Thank You Gift Email` (e.g. with `Final Offer Email` and `Early Access Email`) actually correct?**
  _`VIP Thank You Gift Email` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Thank You Email`, `Review Request Email`, `Early Access Email` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Are the 2 inferred relationships involving `Bestsellers Email` (e.g. with `Welcome Email` and `Reminder Email`) actually correct?**
  _`Bestsellers Email` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `Reminder Email` (e.g. with `Bestsellers Email` and `Last Chance Email`) actually correct?**
  _`Reminder Email` has 2 INFERRED edges - model-reasoned connections that need verification._