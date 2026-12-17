# Berry on GitHub Pages: a shareable dashboard, no API, no keys

This version uses **no paid API at all**:

- **Stock prices** come from **Google Finance**, through a Google Sheet that you own and maintain.
- **The school inventory** is saved in your browser.
- **Voices** are the free accent voices built into your device.
- The site shows two things: **Live markets** and **School inventory**. Chat needs Claude, so it isn't part of this shareable site; you can still chat with Berry in its claude.ai version.

Your free web address will be `https://YOUR-USERNAME.github.io/berry/`, which you can share with anyone. If you'd like a custom name such as `berry.in`, buy the domain from any registrar and add it under **Settings → Pages → Custom domain** (GitHub's guide explains the DNS steps).

**Before you share:** paste your Google Sheet link into `SHEET_CSV` (step 1) so visitors see prices. A link saved in Settings only works in your own browser. Each visitor's school inventory is their own and saved in their browser; they can try it with **Load example school**.

## Step 1: set up your Google Finance sheet (5 minutes)

1. Upload `berry-stocks-google-sheet.xlsx` to Google Drive and open it with Google Sheets (**File → Save as Google Sheets**).
2. On the **Prices** tab, column A holds Google Finance symbols:
   - `NSE:RELIANCE`
   - `BOM:500325` (BSE)
   - `NASDAQ:AAPL`
   - `INDEXNSE:NIFTY_50`
   - `INDEXBOM:SENSEX`

   To add a stock, copy a whole row down and change only column A. To remove one, delete its row. **This sheet is your watchlist**, and Berry shows exactly what's in it.
3. **File → Share → Publish to web.** Choose the **Prices** sheet and **Comma-separated values (.csv)**, click **Publish**, and copy the link.
4. Open `index.html` in a text editor. Near the top of the script, paste the link between the quotes on the `SHEET_CSV` line:
   ```js
   const SHEET_CSV='https://docs.google.com/spreadsheets/d/e/…/pub?gid=0&single=true&output=csv';
   ```
   (Or paste it into Berry → **Settings** instead, which saves it only in that browser.)

The link only shares the prices table, and those are public market numbers anyway. Don't put anything private on that tab.

## Step 2: put it online with GitHub Pages

1. On **github.com**, create a new **public** repository named `berry`.
2. Click **uploading an existing file** and drag in `index.html` and `.nojekyll`. Then click **Commit changes**.
3. Go to **Settings → Pages**. Under Source, choose *Deploy from a branch*, then **main** and **/ (root)**, and click **Save**.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io/berry/`.

To change stocks later, just edit the Google Sheet. The site picks up changes when you press **Refresh** or reload (Google can take a few minutes to update the published copy). To update the site itself, upload a new `index.html`.

## What's on the GitHub Pages site

| Feature | |
|---|---|
| Live prices for your watchlist (Google Finance, may be delayed up to 20 min) | ✓ |
| Key stats: day range, 52-week range, P/E, market cap | ✓ |
| Price chart | Opens on Google Finance (Google keeps historical data inside Sheets and Finance) |
| Position-size calculator | ✓ |
| School inventory, example school, loans, CSV import/export | ✓ saved in this browser. Use Export CSV to back up |
| Read prices aloud in 14 accents (device voices) | ✓ |
| Chat, expert modes, background tasks, "Ask Berry" | Not on this site (claude.ai version only) |

`index.html` is the same file that runs on claude.ai and in the desktop app. It notices where it's running and turns on what works there.
