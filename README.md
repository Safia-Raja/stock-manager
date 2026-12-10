# Stock Manager

Team 10's startup project for CS 175 (Entrepreneurship in Computing), UC Riverside, fall 2026.

Stock Manager helps young professionals (ages 24–35) invest toward a goal like a first home. Users answer a short survey, get a suggested plan split into short-, medium- and long-term buckets, and approve every change our system recommends.

The money in every prototype is simulated. v1 to v4 also use fictional companies and made-up prices. **v5 uses real companies and real 2025 market data** (see below).

## What's in this repo

| Folder | What it is |
|---|---|
| `prototype-v5/` | **The current prototype.** Built from v2 with the professor's Activity 3 feedback: survey and a risk dial that also sets the stock share, trades you approve, a balance-based fee, employer benefit, instant withdrawals and saving streaks. |
| `prototype-v4/` | A cleaner, more professional visual pass (built from v3). |
| `prototype-v3/` | A more visual pass with a house hero and colored buckets (built from v2). |
| `prototype-v2/` | v1 plus UX research fixes: "why we ask", saved sign-up, undo, guided tour. |
| `prototype/` | The original prototype (v1). |
| `research/` | Competitor review of Acorns, Betterment, Wealthfront, Fidelity Go and Titan. |
| `color palettes/` | The "Harbor" color palette, light and dark. |

Each prototype is a single `index.html` with no build step. Older versions are kept as they were, for comparison. **Make new changes in `prototype-v5/`** unless the team agrees otherwise.

## Run it

Open `prototype-v5/index.html` in any browser (double-click it). That's it.

The left panel holds demo controls: move time forward a week, trigger a sudden stock drop, switch between "Ask me first" and "Do it for me", and open the employer view. Try **Load Jordan's sample** for an account that's 12 weeks in.

### Real 2025 data in v5

The demo calendar starts on **Jan 1, 2025**. Each "Next week" moves one real week forward, and the demo stops on **Dec 31, 2025** (52 weeks), the last week of data.

- **Companies (24):** NVDA, AMD, AVGO, LRCX, MU, INTC, PLTR, ORCL, MSFT, GOOGL, AAPL, AMZN, META, TSLA, NFLX, GEV, LLY, JPM, WMT, plus one company per industry a user can exclude: TPB (tobacco), STZ (alcohol), DKNG (gambling), LMT (weapons), XOM (fossil fuels).
- **Funds:** SGOV (short-term bucket), AOM (medium-term bucket) and VOO (long-term bucket). The app still shows their plain names.
- **Prices:** weekly closes from Yahoo Finance, taken each Wednesday or the last trading day before it. Stock prices are split-adjusted (Netflix's Nov 2025 10-for-1 split means its early-2025 prices show about $90, not $900). Fund prices include reinvested dividends. The 13 weeks before Jan 1 (Oct to Dec 2024) give the charts some history on day one.
- **Company numbers** (profit margin, sales growth, debt to equity, yearly sales): from each company's 10-K and 10-Q filings with the SEC (EDGAR), over the trailing 12 months. A company starts with its latest filing before Jan 1, 2025, and every 13 weeks the screen rechecks it against the latest filing made by then.
- **Volatility** is measured from each stock's weekly prices during 2024.
- The **Sudden drop** and **Drop + bad news** demo buttons are still pretend events layered on top of the real prices.

If your browser blocks the page when opened as a file, run a local server from the repo folder instead:

```
python -m http.server 8000
```

Then go to http://localhost:8000/prototype-v5/.

## Working together

1. **Accept the invite.** Safia adds each teammate as a collaborator. Accept it from the email or from https://github.com/notifications.
2. **Clone the repo** (once):
   ```
   git clone https://github.com/Safia-Raja/stock-manager.git
   cd stock-manager
   ```
3. **Start each change on its own branch**, named after what it does:
   ```
   git checkout main
   git pull
   git checkout -b fix-withdraw-copy
   ```
4. **Edit, then commit and push:**
   ```
   git add .
   git commit -m "Reword the withdrawal confirmation"
   git push -u origin fix-withdraw-copy
   ```
5. **Open a pull request** on GitHub (it offers a button after you push) and ask a teammate to look before merging into `main`.

Don't have git? GitHub Desktop (https://desktop.github.com) does all of the above with buttons.

### Tips

- Pull before you start (`git pull` on `main`) so you're working on the latest version.
- Two people editing the same part of `index.html` at once causes merge conflicts. Say in the group chat which screen you're working on.
- Keep the pitch, the financial model and the prototype telling the same story: same prices, same seed amount, same team roles. The instructor marks down inconsistencies.

## Team

Safia Raja · Anthony Emery · Amaya Johnson · Isaac Ja · Jayden Trieu
