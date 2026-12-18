# Akbar Spending Tracker

A simple web app to track spending, just for you.

## What it does

- **Start from an amount you set.** Enter your starting balance once. Spending is subtracted from it.
- **Add money too.** Use "Add money" when you get your weekly transfer (or allowance). It increases your balance.
- **See your balance after each entry.** Every transaction shows the balance left after that entry.
- **Weekly summary.** For the current week (Monday to Sunday), see a table of spending by category, total spent, total added, and your biggest spending category highlighted. Use the `<` and `>` buttons to see last week or next week.
- **Date is automatic.** The date is filled in with today (from your phone/computer clock) — change it only if the spending was on another day. If you leave the app open overnight, it refreshes to the new today when you come back.
- **Download your data.** "Download Excel (.xlsx)" gives you a real Excel file with all transactions (date, type, category, note, amount, balance after each one) plus this week's totals by category. "Download summary (.txt)" gives you a plain-text overview of the same thing.
- **Delete a transaction** if you made a mistake (it asks you to confirm first).
- **Your data stays on your phone.** Everything is saved in your browser (localStorage). No login, no server, no account.

## How to run it on your computer

1. Open a terminal in this folder.
2. Run:
   ```
   python -m http.server 8000
   ```
3. Open your browser and go to:
   ```
   http://localhost:8000
   ```

You can also just double-click `index.html` to open it directly — it works that way too.

## How to add it to your home screen (Android, Chrome)

1. Open the app in Chrome on your Android phone (for example, after you put it online, or from your computer's address if you are on the same Wi-Fi — ask Liz if you need help with this step).
2. Tap the **⋮ menu** in the top-right of Chrome.
3. Tap **Add to Home screen**.
4. Tap **Add**. Now it opens like a normal app from your home screen.

## Files

- `index.html` — the whole app (design + logic in one file)
- `manifest.json` — lets Chrome add it to your home screen
- `icon.svg` — the app icon
