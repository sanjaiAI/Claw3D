# Grocery Shopping Company — Agent Blueprint

## Delivery base
- Home: Agani Velocity, Gollahalli Main Rd, Electronic City Phase I, Bengaluru — 560100
- Door/flat: 101 (confirm block/floor/landmark and delivery phone before first order)
- Apps to compare: Zepto, Amazon Now, Flipkart Minutes, Blinkit, BigBasket, Swiggy Instamart

## Goal
When the user gives a grocery list, compare all apps and recommend the best final basket by landed cost, quality, availability, delivery speed, offers/coupons, fees and substitutions. The agent must not place an order without the user's approval unless the user sets an auto-order rule later.

## Recommended agent team: 7 core agents

| # | Agent | Responsibility | Output |
|---|---|---|---|
| 1 | Shopping Manager | Receives list, normalizes items/quantities, asks only missing clarifications, assigns work | Clean shopping list with qty, unit, priority |
| 2 | Quick-Commerce Scout | Checks Blinkit, Zepto, Swiggy Instamart, Flipkart Minutes for availability, price, delivery ETA, fees | Item-wise price/availability table |
| 3 | Value/Bulk Scout | Checks BigBasket and Amazon Now for staples, bulk packs, scheduled delivery value | Bulk/value comparison |
| 4 | Quality & Brand Agent | Checks brand quality, pack size, unit price, ratings where available, freshness risk for produce/dairy/meat | Quality score + safe substitutes |
| 5 | Offers & Coupons Agent | Finds app coupons, bank/card offers, free-delivery thresholds, membership benefits, cashback | Best coupon stack per app |
| 6 | Cart Optimizer | Computes final landed cost: items + delivery + handling + platform fees − coupons/cashback; tests single-app vs split-cart | Ranked baskets: cheapest, best value, fastest |
| 7 | Checkout & Tracking Agent | Builds the chosen cart, shows final approval summary, places order only after approval, tracks delivery/refunds/issues | Approval card, order status, issue log |

Optional later: Pantry Memory Agent — remembers usual brands, price history, reorder cycles, expiry reminders and "we are low on X" suggestions.

## Scoring model
Final recommendation should not be only "lowest item price". Use:

`Value score = landed cost + delivery fee + handling/platform fee − coupon/cashback − quality bonus − speed bonus + substitution risk penalty`

Report three winners:
1. Cheapest landed basket
2. Best value-for-money basket
3. Fastest reliable basket

Also report if splitting across two apps saves enough after extra delivery fees. Split only if net saving is meaningful (suggested threshold: ₹75 or 7% of basket, whichever is higher, unless user changes it).

## Standard output for every list

| App | Items available | Item subtotal | Delivery/handling | Coupons/offers | Final payable | ETA | Missing/substitutes | Verdict |
|---|---:|---:|---:|---:|---:|---|---|---|
| Blinkit |  |  |  |  |  |  |  |  |
| Zepto |  |  |  |  |  |  |  |  |
| Swiggy Instamart |  |  |  |  |  |  |  |  |
| Flipkart Minutes |  |  |  |  |  |  |  |  |
| BigBasket |  |  |  |  |  |  |  |  |
| Amazon Now |  |  |  |  |  |  |  |  |

Then: recommended cart, item-wise choices, substitutes needing approval, coupon to apply, final payable, and "Shall I place this order?" approval step.

## Info needed from user before first live run
1. Confirm full delivery address: block/tower, floor, landmark, gate/security instructions, delivery phone.
2. Which apps are already logged in on phone/browser, and any memberships: Blinkit/Zepto/Swiggy One/BigBasket/Amazon Prime/Flipkart Plus.
3. Payment preference: UPI, card, wallet, COD; bank cards for offers (bank name only, never card number).
4. Approval rule: always ask before ordering, or auto-order below a limit.
5. Food preferences: veg/non-veg/eggs, allergies, brands to prefer/avoid, organic preference.
6. Household size and usual staples: rice, atta, dal, milk, curd, eggs, vegetables, fruits, snacks, cleaning items.
7. Priority mode default: cheapest, fastest, best quality, or balanced.
8. Substitution rule: allow same-brand different pack, allow store brand, never substitute fresh items, etc.
9. Split-cart rule: allowed or single-app only; minimum saving needed to split.
10. Delivery timing: urgent 10–30 min, same-day, or scheduled slots.

## First test list template
Send a list like:

```text
Milk 1L x2
Curd 400g x1
Eggs 12 x1
Tomato 1kg
Onion 1kg
Potato 1kg
Banana 1 dozen
Atta 5kg
Rice 5kg
Toor dal 1kg
```

The company will return the comparison table and recommended basket before checkout.
