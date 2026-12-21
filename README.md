# TrueCost

**See the real rate before you sign.**

TrueCost is a self-contained FinTech web application designed to make loan offers easier to understand and compare. It exposes hidden fees, flat-rate interest distortions, upfront disbursal deductions, misleading “0% No-Cost EMI” claims, and potentially predatory contract clauses.

The application uses exact monthly IRR calculations to estimate **True Effective APR**, visualizes the difference between the amount borrowed and the amount actually received, and lets users stress-test repayment scenarios across **India (RBI KFS)**, **USA (CFPB TILA)**, **UK (FCA Consumer Duty)**, and **EU (EU CCD2)** contexts.

> **Core idea:** Compare the real cost of credit—not just the advertised rate.

---

## Why TrueCost?

Loan apps, BNPL checkouts, and credit cards may advertise attractive headline rates while placing important costs in the fine print. These can include processing fees, platform charges, forced insurance, taxes on EMI interest, late-payment charges, and compounding penal interest.

TrueCost brings these costs into one place. It helps users inspect offers, understand repayment schedules, compare alternatives, simulate financial stress, and prepare questions or notices before taking action.

## Features

TrueCost includes **20 core financial auditing, simulation, and action features**, supported by global localization and an institutional-style user experience.

### 1. Cost & Fine-Print Auditing

1. **Credit Offer Ledger** — A filterable and sortable directory of 20 synthetic credit offers: 5 Grade-A benchmark offers and 15 predatory or misleading examples. Includes Watchlist bookmarks, responsive mobile cards, and live JSON import.
2. **Advertised vs. True Effective APR Rings** — Dual circular gauges compare the advertised rate with the effective APR calculated using monthly IRR math.
3. **Disbursal Cut Waterfall (Borrowed vs. Received)** — Breaks down processing fees, platform charges, forced insurance, and taxes deducted before the loan is disbursed.
4. **No-Cost EMI Myth Buster** — Explains three potential hidden costs of “0% EMI”: forfeited cash discounts, upfront fees, and taxes on monthly EMI interest.
5. **Flat vs. Reducing Rate Truth Toggle** — Compares flat-rate pricing with reducing-balance amortization, showing principal and interest month by month.
6. **Regulatory Transparency Grade (A–F)** — Scores offers across five consumer-protection checks and adapts its regional context to RBI KFS, CFPB TILA, FCA Consumer Duty, and EU CCD2.
7. **Terms & Clause Analyzer + Local PDF KFS Scanner** — Translates potentially problematic clauses into plain English. Users can paste contract text or upload a KFS PDF or `.txt` file. PDF parsing is performed locally in the browser using `pdf.js`, with numerical high-rate heuristics and a live 0–100 Contract Risk score.

### 2. Interactive Risk & Stress Simulators

8. **Miss 1 EMI: 6-Month Domino Simulator** — Models how bounce charges, late fees, and penal interest can accumulate over six months after a missed payment.
9. **Minimum-Due & Rollover Debt Spiral** — Plots 12–24 month balance projections for 5% credit-card minimum-due scenarios and 15-day payday-loan rollovers.
10. **Early Foreclosure Trap Slider** — Illustrates lock-in periods and potential 3%–6% prepayment penalties when closing a loan early.
11. **Salary-to-EMI Stress Meter (DTI)** — Calculates the monthly debt-to-income ratio and flags scenarios where total EMIs exceed the 35%–40% safety threshold used by the simulator.
12. **Bureau-Weighted Credit-Score Impact Simulator** — Models potential score movement using CIBIL, FICO, Experian, and SCHUFA-style factors, including starting score, credit-history length, credit mix, utilization, missed-EMI events, and enquiries.

### 3. Comparison, Negotiation & Export Tools

13. **Transparent Alternatives (Exact Safe-Switch Savings)** — Re-amortizes Grade-A benchmark offers using the same principal and tenure to estimate potential savings.
14. **Head-to-Head Offer Comparison** — Compares two offers—including custom-saved loans—across total cost, worst-case penalties, and a safer-pick verdict.
15. **Custom Offer Evaluator (Savable)** — Provides a live IRR and Trap Score sandbox. Custom-audited offers can be saved to the main Ledger and used in comparison tools.
16. **Multi-Loan Payoff Optimizer (Avalanche vs. Snowball)** — Helps prioritize Watchlist debts while accounting for loan-specific lock-in periods, foreclosure penalties, and modeled Month-6 floating-rate increases.
17. **Fee-Waiver & Negotiation Simulator** — Tests fee waivers, insurance opt-outs, and cash-discount retention, recalculates True APR, and generates a copyable lender negotiation script.
18. **Regulatory Grievance & Cooling-Off Notice Generator** — Drafts cooling-off exit notices or ombudsman complaints tailored to RBI, CFPB, FCA, or EU contexts.
19. **Before You Sign Executive Brief** — Generates a shareable and printable summary of True APR, hidden fees, and identified red flags.
20. **Amortization CSV & Audit JSON Export** — Downloads the monthly amortization schedule and structured audit report directly from the client.

### 4. Platform, Localization & Brand Experience

- **Multi-region engine (India, USA, UK, and EU):** Switches regional lender examples and credit structures, applies the configured regional tax and IRR assumptions (including 18% GST in the India model and 0% in the US/UK/EU model), and provides an editable FX multiplier.
- **Institutional user experience:** Includes a custom **TC.** monogram and favicon, the tagline “See the real rate before you sign.”, and light/dark theme support.
- **Frictionless onboarding:** Offers a one-click Guest Instant Demo alongside Sign In / Create Account, a non-blocking Quick Start bar, and an interactive three-step guided tour.

---

## Quick Start

Clone or download this repository to access the documentation and sample offer dataset.

```bash
git clone https://github.com/vishnupriyakv2008-ctrl/tc.git
cd tc
```

**Dataset:** `fineprint_xray_20_offers.json` is included in the repository. If the TrueCost application provides an **Import JSON** control, select this file to load the sample offers. The application must be configured to read this filename or the corresponding relative path.

> **Running the web app:** The repository currently documents the application and includes its sample dataset. To run or deploy the interface, add the application entry file (for example, `index.html`) and any required assets. Then open `index.html` in a modern browser or deploy the folder as a static site.

## Project Files

| File | Purpose |
| --- | --- |
| `fineprint_xray_20_offers.json` | Complete synthetic dataset containing 20 loan, BNPL, and credit-card offers, including repayment schedules, fees, true-cost metrics, risk indicators, and fine-print clauses. |
| `README.md` | Project overview, feature documentation, dataset guide, and setup guidance. |

### Dataset overview

| Attribute | Value |
| --- | --- |
| Dataset name | FinePrint X-Ray — 20 Synthetic Loan, BNPL & Credit Card Offers |
| Version | 1.0.0 |
| Currency | INR |
| GST assumption | 18% |
| Total records | 20 |
| Fair benchmark examples | 5 |
| Predatory or misleading examples | 15 |

**Offer categories:** 6 Instant Loans, 3 Personal Loans, 3 Credit Card EMIs, 3 BNPL / Consumer EMI offers, 3 No-Cost EMI offers, and 2 Credit Card Revolving offers.

Each offer record includes its offer and lender labels, category, advertised headline, loan terms, upfront disbursal deductions, true-cost metrics, penalty and foreclosure scenarios, RBI KFS checklist results, highlighted fine-print clauses, and an amortization schedule. The dataset is synthetic and intended for product demonstrations, testing, and financial-literacy education.

## Deployment

### GitHub Pages

1. Ensure the static application entry point is named `index.html`.
2. Commit and push the application files and any required companion data files.
3. In the repository, open **Settings → Pages**.
4. Select the deployment branch and repository root (or the appropriate folder), then save.
5. Open the published Pages URL after the deployment completes.

### Vercel or Netlify

1. Import the GitHub repository into Vercel or Netlify.
2. Configure the project as a static site if framework detection does not identify it automatically.
3. Set the output directory to the folder containing `index.html`.
4. Deploy the project.

For a single-file build, the HTML file can also be opened locally without a build step.

---

## Suggested 60-Second Demo Flow

A quick walkthrough for a presentation or hackathon judging session:

1. **Instant entry:** Choose **Continue as Guest (Instant Demo)** from the welcome screen.
2. **Expose a costly offer:** Open the Ledger and audit a sample offer such as `FP-07` (FlashRupee Instant Personal Cash) to inspect the advertised-versus-True-APR gap and upfront disbursal deductions.
3. **Scan the fine print:** Open **Terms & Clause Analyzer**, load the sample contract or upload a KFS PDF, and review clause highlights and the Contract Risk score.
4. **Explore negotiation options:** Use the Negotiation Simulator to test removing forced insurance or waiving fees, then generate a negotiation script or grievance/cooling-off notice.
5. **Switch regions:** Change the region selector to compare the India, USA, UK, and EU models and inspect the corresponding currency, tax, and IRR assumptions.

---

## Technology

The documented application stack includes:

- **Frontend:** Vanilla HTML5 and ES6+ JavaScript
- **Styling:** Tailwind CSS 3.4.17
- **Charts:** Chart.js 4.4.1
- **Icons:** Lucide Icons 0.460.0
- **Client-side PDF parsing:** Mozilla PDF.js 3.11.174
- **Typography:** Instrument Serif, Inter, and JetBrains Mono

The application is designed to perform its offer calculations, simulations, PDF parsing, and exports client-side; no backend or API key is required for the guest demo described here.

## Important Disclaimer

All 20 bundled credit offers are **synthetic examples** created for educational and demonstration purposes. They are not real lender offers or endorsements. Credit-score projections, regulatory grades, tax assumptions, and generated regulatory templates are illustrative models and may not reflect every jurisdiction's current requirements or an individual's circumstances.

TrueCost is an educational decision-support tool. It does **not** provide formal financial, legal, tax, or credit advice. Verify loan terms and applicable regulations with the relevant lender or qualified professional before making financial decisions.
