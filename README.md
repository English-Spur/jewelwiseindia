# JEWELLWISE INDIA
**Know More. Calculate Better. Buy Smarter.**

Made by **SHOVAN KAPRI** *(15+ Years of Experience in Indian Retail Jewellery Sales Trade)*

## Overview
JEWELLWISE INDIA is a Bengali-first, bilingual (Bengali & English) Jewellery Buying Intelligence Platform designed for Indian jewellery buyers, showroom professionals, and students.

## Project Structure
```
jewelwise-india/
├── index.html
├── README.md
├── css/
│   └── styles.css
├── data/
│   └── reference-data.js
├── translations/
│   └── dict.js
├── js/
│   ├── engines.js
│   └── app.js
└── tests/
    └── run-tests.js
```

## Key Modules & Formulas
- **Central Calculation Display Standard**: Exact reference conversions (e.g., `1 ct = 200 mg`, `1 Ratti = 182 mg`) omit `Approx.`; practical/rounded estimates always display `Approx.` / `প্রায়`.
- **Interactive Karatage Rate & Conversion Chart (9K–24KF)**: Click any karat row or Chart.js bar to view instant fineness, pure gold %, BIS hallmark grade status (24KS `995` vs 24KF `999` bullion), and equivalent weights.
- **Gold Jewellery Price Calculator**: `Net Weight = Gross - Stone - Non-Gold`, explicit rate-basis scaling, making charges (`%`, `₹/g`, fixed), wastage, GST (`3%` HSN 7113), and Option A (`₹0`) / Option B (`per article × qty`) hallmarking.
- **Gold Purity Exchange vs. Alloy Manufacturing**: Strictly separated engines (`Target Weight = Old Net Weight × Old Fineness / Target Fineness`), never auto-applying arbitrary loss percentages.
- **Silver (IS 2112:2025), Platinum, Diamond & Unit Converter**: Configurable regional Ratti (`182mg` default).
- **GST Tax Intelligence Engine**: Verified against CBIC / GST Council HSN schedules (7113 `3%`, 7102 cut diamonds `1.5%`, 7103 loose gemstones `0.25%`, SAC 9988 job-work `5%`, separate hallmarking fee marked `Requires verification`).

## Official Reference Sources (Verified 2026-12-14)
- Bureau of Indian Standards (BIS): https://www.bis.gov.in/ (IS 1417 Gold, IS 2112:2025 Silver, HUID)
- Central Board of Indirect Taxes and Customs (CBIC): https://www.cbic.gov.in/

## Running Automated Tests
```bash
node tests/run-tests.js
```

## GitHub Pages Deployment
1. Push the `jewelwise-india/` directory contents to a GitHub repository.
2. Go to **Settings → Pages → Build and deployment → Deploy from a branch (`main` / `/root`)**.
3. Open your live GitHub Pages URL.

## Known Limitations & Future SaaS Roadmap
- Version 1 stores preferences and saved estimates in browser `LocalStorage` (not a cloud account).
- Metal rates are user-entered manual references, not live market feeds.
- Future SaaS tiers (Free, Premium, Professional) will add Firebase/Supabase auth, cloud sync, and Razorpay billing.
