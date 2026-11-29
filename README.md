# Order Rescue

Prototype of an agentic dispatch product for quick commerce. It finds orders likely to be cancelled by riders, fixes the cause early, and reassigns to the nearest idle rider when a cancel still happens.

All data is simulated. The cancel risk is a hand-set formula, not a trained model.

## Tabs
- Live operations: filter by region and dark store, see orders at risk and what the agent did.
- Oversight: five health numbers, limits, alerts, and a stop button.
- Audit report: every action, with filters, review flags and CSV copy.
- How to use and prove it: prerequisites, data flow, agent functions, pilot plan, success rules.
- Impact dashboard: before and after, pilot against control, and annual value per dark store (illustrative figures).

## Run locally
Open `index.html` in a browser. No build step.

## Deploy on Vercel
Import this repo in Vercel and deploy. Framework preset: Other. No build command.
