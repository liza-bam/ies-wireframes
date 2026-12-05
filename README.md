# IES wireframes

Live: https://sandy.tayts.com/intuit/wireframes/ (published from `site/intuit/wireframes` in the portfolio repo)

Interactive wireframes of Intuit Enterprise Suite for four people, each with every screen their tasks need, the Actions and Agent panels and the pop-ups:

- Accounting staff: Feed, Bank, Bills, Invoices, Reconcile, Intercompany
- Finance lead: Close, AI review, Reports, Scorecard, Budgets, Bills, Setup
- Project manager: Jobs, Budget, Change orders, Purchase orders, Time, Billing, WIP, Reports
- Outside accountant: Close, Bank, Intercompany, Reports, Cleanup, Setup

The bar at the top picks a person, a screen and a breakpoint at its real width: phone 390, tablet 834, small display 1200, desktop 1440.

- `index.html`: every screen and pop-up as a template (`s-` screens, `p-` pop-ups; other people's ids start with `lead-`, `pm-` or `oa-`)
- `board.css`: the board's styles; `page.css`: what makes them work at real widths
- `app.js`: people, screens, pop-ups and the preview bar
