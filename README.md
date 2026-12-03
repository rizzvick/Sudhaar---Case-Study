# Sudhaar: A Debt-Resolution and Credit-Rebuild App for India

> A structured resolution and credit-rebuild app for India's underserved, credit-distressed borrowers.

**Author:** Ritvick Bharadwaj · B.Tech Mechanical Engineering, NSUT
**Type:** Product case study (originally prepared for a product management take-home assignment)
**Full write-up:** [sudhaar-case-study.pdf](sudhaar-case-study.pdf) · **Prototype:** [Figma link](ADD-YOUR-FIGMA-LINK-HERE)

---

## The Problem

Most credit products help people *get* credit or *improve* a score. Very few help a borrower who has **already fallen behind**. Someone with three overdue loans across different lenders has no single place to see the full picture, no plain-language explanation of what "settlement" or "restructuring" means, and no clear idea of what to do next. Meanwhile, collection calls add stress and make it hard to tell what's real.

**The insight:** borrowers don't need another score. They need one place to understand all their debt, decide what to do about each loan, and get back into formal credit safely.

## Who It's For

**Primary persona: Anil, 36, mobile-repair shop owner and gig worker in Ghaziabad**

| | |
|---|---|
| Income | ₹18–25K/month, varies week to week |
| Debt | ₹1.2L NBFC personal loan (94 days past due) + ₹35K credit card (61 DPD) + ₹15K kirana/BNPL udhaar (12 DPD) |
| Device and literacy | Android + 4G, comfortable with UPI and WhatsApp, prefers Hindi |
| Core question | *"What happens if I don't pay, and what's the least painful way to get out of this?"* |

A secondary persona (new-to-credit users) is deliberately left out of the MVP and addressed later through the Rebuild module.

## The Journey

| Stage | Pain today | What Sudhaar does |
|---|---|---|
| 1. Distress | Loans scattered across places | One view of every loan, with what needs attention now |
| 2. Discovery | Score apps show a number, not what to do | Neutral place to understand and resolve debt, not another lender |
| 3. Diagnosis | Jargon: settlement, restructuring, write-off | Plain-language summary of each loan |
| 4. Decision | Nobody explains cost, time and credit impact | One recommended path, with reasons |
| 5. Action | Doesn't know what to say or bring | Scripts, templates and a checklist |
| 6. Resolution | No proof it's over | Payment records and lender confirmations in one place |
| 7. Rebuild | Doesn't know how to re-enter credit safely | Habit coaching and progress tracking |

## Prototype

Three key screens showing the core flow: see what you owe, understand what to do next, and act.

| Debt Map | Negotiation Kit | Loan Details and Recommended Pathway |
|---|---|---|
| ![Unified Debt Map](assets/screen-1-debt-map.png) | ![Negotiation Kit](assets/screen-2-negotiation-kit.png) | ![Loan Details](assets/screen-3-loan-details.png) |

## Product Strategy

### MVP scope

| Priority | Feature | Notes |
|---|---|---|
| **P0** | Unified Debt Map | Account Aggregator (with consent) plus manual entry for informal/BNPL debt |
| **P0** | Diagnosis Engine | Rule-based (overdue days, lender type, loan size) to suggest settlement, restructuring, foreclosure or dispute |
| **P0** | Guided Action Toolkit | Document checklist, OTS calculator, letter templates, call script |
| **P0** | Resolution Tracker | Promises-to-pay, instalments, key dates |
| **P1** | Credit Rebuild Coach | After the debt is resolved |
| **P1** | Counsellor chat | For multi-lender or legally unclear cases |
| **P2** | Regional-language peer community | Needs moderation |
| **P2** | Resolution marketplace | Verified offers from ARCs/NBFCs, once there is enough data and trust |

### Key decisions

| Decision | Why |
|---|---|
| Design for **one** persona first | Understand one real, painful situation before generalising |
| **Rule-based** diagnosis instead of ML | For someone under financial stress, a limited product is fine, but a wrong recommendation isn't |
| **No lending** and no general finance chatbot | Sudhaar has to feel neutral. If it also offers loans, users will question its advice |
| **Don't charge the borrower** | Trust is the product. Revenue comes from lenders/ARCs |

### Competitive gap

| Player | What they do | Gap Sudhaar fills |
|---|---|---|
| CRED | Bill pay, rewards, score display for healthy-credit users | No resolution path; wrong segment |
| Paisabazaar / BankBazaar | Product comparison, lead-gen for lenders | Paid for originating credit, not resolving it |
| OneScore / CRIF apps | Free score tracking, generic tips | Show the number, not what to do about an overdue loan |
| Recovery agents / informal lawyers | One-off, high-pressure help | No structure, record or protection for the borrower |

## Metrics

**North Star: % of cases successfully resolved.**
Monthly active users rewards engagement even when a user feels overwhelmed and leaves. Total ₹ resolved could push the product towards a few large loans. The resolution rate measures how many borrowers are actually helped, with total debt resolved as a secondary business metric.

**Funnel:** Install → Signup → Data linked → Diagnosis viewed → Pathway chosen → Action initiated → Resolution confirmed → Rebuild engaged

**Where drop-offs are expected, and how I'd diagnose them:**

| Drop | Likely cause | Diagnosis approach |
|---|---|---|
| Signup → data linked | Hesitancy to share financial data | Separate consent screen *viewed* from consent *given*; test trust messaging such as "We are not a lender" |
| Diagnosis → pathway chosen | Decision paralysis; fear that "settlement" makes things worse | Time-on-screen plus a 1-tap "what stopped you?" micro-survey at exit |
| Pathway → action initiated | Settlement needs lump-sum cash the user doesn't have | Tag drop reason by loan size and DPD bucket; affordability vs trust problem |
| Action → resolution confirmed | Depends partly on lender responsiveness | Track response time per lender and feed it back into recommendations |

## Business Math

### Market sizing (bottom-up, assumptions labelled)

| Layer | Size | Basis |
|---|---|---|
| Credit-eligible adults (18–60) | ~890 million | TransUnion CIBIL estimate |
| Ever-credited | ~660 million | ~74% have accessed retail credit |
| **TAM**: currently distressed | ~10–15 million | **Assumption:** 4–6% blended active-distress rate on ~250M credit-active population |
| **SAM**: reachable via smartphone | ~5–7.5 million | **Assumption:** about half of distressed users |
| **SOM**: Year 2 | ~75,000–150,000 registered; ~15,000–25,000 resolutions/yr | **Assumption:** 1–2% of SAM, 15–20% reaching verified resolution |

> No single public source gives an exact cross-lender distress headcount, so the TAM figure is a stated estimate, not a cited one.

### Unit economics (cohort of 1,000 acquired users)

| Step | Conversion | Users |
|---|---|---|
| Acquired | | 1,000 |
| Linked ≥ 1 loan | 55% | 550 |
| Pathway chosen | 60% | 330 |
| Action initiated | 70% | ~230 |
| Resolution confirmed | 45% | ~105 |

- **CAC:** ~₹150–250 per user (community and zero-budget channels)
- **Revenue per resolved case:** ~₹1,980 (≈4% lender/ARC success fee on ~₹45,000 average debt, plus Rebuild coaching and partner activations)
- **Revenue per acquired user:** ~₹208, roughly break-even against a ~₹200 CAC
- **LTV (resolved users):** ~₹3,000–3,500 over an 18-month rebuild journey, giving LTV/CAC of ~15:1 for this group, but close to 1:1 once users who never resolve are included

### Biggest risk

The unit economics are thin and the resolution rate is low. Three levers change this materially:
1. **Take rate:** use volume leverage with ARCs/NBFCs to move from ~4% towards 6–8%
2. **Conversion:** improve pathway → action → resolution through better scripts and human escalation (product work, no CAC cost)
3. **Distribution:** genuinely free channels, so CAC falls over time

## Zero-Budget Distribution

| Channel | Why it works |
|---|---|
| Kirana and CA/tax-filing shops (referral QR) | Places Anil already trusts |
| WhatsApp community groups | Regional-language explainers where the audience already is |
| Vernacular YouTube finance creators | Builds on existing trust |
| Gig-platform and staffing-agency tie-ups | Reaches the exact borrower segment |
| SEO on distress searches ("loan settlement charges") | Catches people actively looking for help |

## What I'd Do Next

- Validate the persona and the "what stopped you?" hypotheses with 10–15 borrower interviews
- Pilot the Diagnosis Engine rules with a financial counsellor to check recommendation quality
- Test the trust messaging on the consent screen
- Build a sensitivity model for take rate, CAC and resolution rate

## Repository Contents

```
├── README.md
├── sudhaar-case-study.pdf     # full original write-up
├── assets/                    # prototype screenshots
└── prototype/                 # Figma link / notes
```

---

*This is an independent product case study. Market figures are estimates built from public data and stated assumptions.*
