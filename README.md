# NoMDR — a field guide to India's merchant payment fee

**Live:** https://nomdr.cashlessconsumer.in

What MDR actually is, every name it hides under (TDR, MSC, convenience fee, platform fee, PPI interchange…), the notified UPI MDR framework effective **15 October 2026** (0.4% above ₹2,000, cap ₹300; flat ₹5 essential sectors; 0.02% capital markets; P2PM ≤ ₹1 lakh/month exempt), a **category ↔ MCC crosswalk**, consumer rights under the DFS/NPCI FAQ, and a fully referenced timeline 2016→2027.

## Build & deploy

Plain static HTML/CSS/JS — no build step, no dependencies. `index.html` is the whole site.

- Repo: `CashlessConsumer/nomdr` → GitHub Pages (branch `main`, root)
- CNAME: `nomdr.cashlessconsumer.in` → DNS CNAME at Netlify (NS1) → `cashlessconsumer.github.io`

## Provenance

Every claim resolves to a numbered reference in §10 of the page. Primary anchors:
- DFS (MoF) + NPCI FAQ, 15 Sept 2026 (PDF on financialservices.gov.in)
- MoF gazette notification, 14 Sept 2026
- RBI/2017-18/105 (debit MDR caps, 2017), PSS Act §10A (2020), RBI Discussion Paper on Charges (2022)

Caveat maintained on-page: the framework publishes **no MCC list** — the MCC table is a sourced crosswalk (Visa/Mastercard manuals + bank MCC circulars) to the FAQ's sector words; acquirer categorisation governs.

Part of the CashlessConsumer payments stack: [The True Cost of UPI](https://cashlessconsumer.zo.space/upi-cost-paper) · [Cheaper than UPI](https://cashlessconsumer.zo.space/upi-alternatives) · [Payments Stat Hub](https://cashlessconsumer.zo.space/payments-hub) · `Projects/upi-mdr-timeline/`
