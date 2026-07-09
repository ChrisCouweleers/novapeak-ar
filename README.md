# NovaPeak AR & Deductions Dashboard

A clean, fast dashboard for tracking **accounts receivable, retailer deductions, and repayments** — all in one place. Built as a single, self-contained web page with no login and no setup.

**🔗 Live app:** [novapeak-ar.vercel.app](https://novapeak-ar.vercel.app/)

---

## What it does

NovaPeak gives finance and operations teams a simple way to keep an eye on money owed and money clawed back by retail partners (think Walmart, Amazon, Target, and other big-box accounts). Everything lives in a single screen organized into tabs:

- **📊 Accounts Receivable** — Track invoices by customer: gross sales, expected net, amount paid, and outstanding balance, with color-coded status (paid, open, overdue).
- **✂️ Deductions** — Log and categorize chargebacks and deductions taken by retailers, and mark them approved or disputed.
- **💳 Repayments** — Follow disputed amounts you're recovering: what was claimed, what's been recovered, and what's still outstanding.
- **📋 Summary** — A roll-up view of the key totals across all your accounts.
- **📝 Notes** — Attach quick notes and reminders (e.g. to a specific invoice) so context doesn't get lost.

## Features

- 🔍 **Search & sort** every table by any column
- 🎯 **Filters** to quickly narrow down by status
- ✏️ **Inline editing** — click a cell to update it, or add and delete rows on the fly
- 🌙 **Light & dark mode** toggle
- ⚡ **Zero install** — it's a single HTML file that runs instantly in any modern browser

## How to use it

1. Open the live app: **[novapeak-ar.vercel.app](https://novapeak-ar.vercel.app/)**
2. Use the tabs at the top to switch between Accounts Receivable, Deductions, Repayments, Summary, and Notes.
3. **Search** with the box on each tab, or click any column header to **sort**.
4. Click a row (or the edit icon) to **update details inline**, add new entries, or remove ones you no longer need.
5. Flip the **dark mode** toggle in the top-right to switch themes.

> **Note:** The dashboard ships with sample data so you can explore it right away. Changes you make are kept in the browser for your current session — it's a front-end demo, so nothing is sent to a server.

## Running it locally

No build step or dependencies required. Either:

- Double-click `index.html` to open it directly in your browser, **or**
- Serve the folder with any static server, for example:

  ```bash
  npx serve .
  ```

## Tech

Plain HTML, CSS, and vanilla JavaScript in a single file — deployed on [Vercel](https://vercel.com/).
