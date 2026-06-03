# Interactive Sales Intelligence Dashboard 📊

A fully interactive BI dashboard built with vanilla JavaScript and Chart.js — demonstrating the same analytical capabilities as Power BI, without any license required.

## Live demo

**→ Open `index.html` in any browser — no server, no install needed.**

## Features

- **4 KPI cards** — Revenue, Gross Profit, GP Margin, Budget Achievement
- **Region filter** — switch between All / EMEA / LATAM / APAC / N. America with one click; all charts and KPIs update instantly
- **5 chart types** — grouped bar, doughnut, horizontal bar (variance), grouped column (quarterly), horizontal bar (products)
- **Performance table** — colour-coded FAV/UNF/NEAR badges per region
- **Dark theme** — professional finance dashboard aesthetic

## Metrics shown

| KPI | Description |
|-----|-------------|
| Total Revenue | Actual FY 2024, filterable by region |
| Gross Profit | After direct costs |
| GP Margin % | GP / Revenue |
| Budget Achievement | Actual / Budget × 100 |
| GP Variance | Actual GP − Budget GP per region |

## Tech stack

```
HTML5 / CSS3 / JavaScript (ES6)
Chart.js 4.x    — bar, doughnut, horizontal bar charts
Google Fonts    — Syne + DM Mono
No frameworks   — zero dependencies beyond Chart.js CDN
```

## How to run

Just open the file:

```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or deploy free to GitHub Pages (see instructions below).

## Deploy to GitHub Pages (free hosting)

1. Push this folder to a GitHub repo
2. Go to repo Settings → Pages
3. Source: Deploy from branch → `main` → `/ (root)`
4. Your dashboard is live at: `https://yourusername.github.io/repo-name`

## Skills demonstrated

- **BI & data visualisation** — multi-chart interactive dashboard
- **JavaScript** — dynamic data filtering, chart updates, DOM manipulation
- **Frontend development** — responsive layout, CSS custom properties, dark theme
- **Finance domain** — variance analysis, KPI design, budget vs actual framing

---
*Author: Mihaela Widmer · MSc Mathematics & Computer Science · linkedin.com/in/mihaela-widmer-6955b7273*
