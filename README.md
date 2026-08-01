# Analytics Dashboard Portfolio

Three self-contained, interactive dashboards built to demonstrate data storytelling across different domains: retail, finance, and machine learning operations. Each is a single HTML file (Chart.js + vanilla JS) with its own visual identity, no build step required.

## Dashboards

| Dashboard | File | Focus |
|---|---|---|
| Retail Sales Analytics | `retail-sales-dashboard.html` | Revenue trends, category mix, regional performance, top products, customer retention |
| Finance Portfolio Monitor | `finance-portfolio-dashboard.html` | Portfolio value vs. benchmark, asset allocation, monthly returns, holdings, rolling volatility |
| AI/ML Model Monitor | `ai-ml-model-dashboard.html` | Training curves, confusion matrix, feature importance (SHAP), model comparison, drift monitoring |

## How to view

Open any `.html` file directly in a browser, or enable **GitHub Pages** on this repo (Settings → Pages → deploy from branch) to get a live shareable link for each dashboard — great for linking directly in your resume or LinkedIn.

## Data note

All figures are synthetic/sample data generated for demonstration purposes — they are not real company or market data. Swap the JS arrays near the bottom of each file for your own dataset (or wire up a `fetch()` call to a real API/CSV) to make it live.

## Stack

- Vanilla HTML/CSS/JS — no framework, no build tools
- [Chart.js](https://www.chartjs.org/) via CDN for all charts
- Google Fonts for typography
- Fully responsive down to mobile

## Why three domains

Built to show range for data science / analytics roles: retail (commercial/business metrics), finance (portfolio & risk analytics), and ML ops (model performance & monitoring) — the three domains most commonly asked about in DS interviews.
