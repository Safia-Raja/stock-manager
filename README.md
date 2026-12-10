# Stock Manager

Team 10's startup project for CS 175 (Entrepreneurship in Computing), UC Riverside, fall 2026.

Stock Manager helps young professionals (ages 24–35) invest toward a goal like a first home. Users answer a short survey, get a suggested plan split into short-, medium- and long-term buckets, and approve every change our system recommends.

Everything in the prototypes is simulated: no real money, prices or companies.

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
