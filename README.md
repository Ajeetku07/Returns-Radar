# Returns-Radar
Product case study: clickable prototype and write-up for a D2C bag brand's returns problem (RTO vs post-delivery returns, net ROAS, claim checker, return flow).
Website: https://breltz-returns-radar.netlify.app
Topics: product-management, case-study, prototype, ecommerce, returns

# Returns Radar: a product case study

A clickable prototype and one-page write-up for a D2C backpack brand whose returns were eroding margin. I built it as a product-discovery case study from a recorded discovery-call transcript provided in a hiring assignment.

**Live prototype:** https://breltz-returns-radar.netlify.app
**Write-up:** [one-pager.pdf](one-pager.pdf)

> Disclosure: "Breltz Bags" is the case-study brand from the assignment. This is a case study, not client work, and I have no access to real data. Numbers tagged **illustrative** in the prototype are placeholders I invented to show the screens. Numbers tagged **from call** were stated in the transcript, and **derived** ones are arithmetic on those.

## The problem
Contribution margin had fallen from 22% to 9%, and returns were the largest named leak. The stated 30% return rate blended RTO (orders refused at the door) with returns after delivery, which have different causes and fixes.

## What I found
Most returned bags came back unused (75-80% grade A), so product quality was not the main cause. The evidence pointed to four things:
1. **Expectation mismatch:** laptop-fit claims, product dimensions and creator videos promised more than the bag was rated for.
2. **Content inconsistency:** filtered reels, lighting, and an out-of-date marketplace listing.
3. **Measurement gaps:** returns, tickets, QC and ad data sit in separate systems, and Meta never learns about a return.
4. **Operational blind spots:** the return-reason dropdown tells nothing, and stock sits in reverse transit for 8-10 days.

## What the prototype does
| View | Purpose |
|---|---|
| Returns today | Splits RTO from post-delivery returns, slices by channel/product/colour/creator, shows stock stuck in reverse transit, and a return-cost calculator |
| Ads after returns | Ranks creatives by net ROAS (Meta ROAS x share kept) instead of gross ROAS |
| Claim check | Checks ad copy against one product spec: Approved, Needs review or Blocked (simulation only) |
| Product page | Laptop-fit checker, colour in different light, illustrative scale guide |
| Return flow | A customer flow that gives specific answers and records a structured reason against the order |

## Approach and limits
- Orders join by order ID. Creator discount codes are a directional attribution signal only, since a code cannot identify the exact ad, and only about 40% of orders had reliable source attribution.
- Proposed MVP sequence: unified dataset, then dashboard and net ROAS, then claim validation and product-page fixes, then a return-flow pilot. It is subject to data access and integration feasibility.
- Predictive return modelling is deliberately postponed until clean, joined history exists.
- Retention incentives in the return flow are proposals that would need operations and finance approval.

## Run it
Open `index.html` in any browser. No build step or dependencies.
