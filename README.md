# HELL — Stock Order

A single-page web app for twice-weekly stocktake and ordering, themed in the
Hell Pizza NZ style (black / blood red / bone) for back-of-house use. Works on your
phone, calculates order quantities from par levels, and downloads a clean order
file. No accounts, no server, no Google Forms.

## What it does
- **Set par levels** (once): the level you want on hand for the week, per item.
- **Stocktake** (each time): type what's on hand. Order auto-calculates as
  `Par − On hand`, never below zero. Items below par turn red.
- **Download order**: saves a dated `.txt` order list, grouped by storage zone,
  showing only what needs ordering.
- Your par levels and numbers save **in the browser on that phone** between
  visits.

## Adding items (limited-time products / supply changes)
1. Tap **Set par levels** at the top.
2. Scroll to the bottom of any section and tap **＋ Add item to [section]**.
3. Type the item name, confirm the section, and tap **Add item**. It appears
   with an amber **ADDED** tag and you can set its par straight away.
4. To remove one, stay in **Set par levels** and tap the **✕** next to an added
   item. Built-in items can't be removed, only added ones.

Added items behave like any other: they take par/on-hand numbers, calculate
order quantities, and appear in the downloaded order file. They save on that
phone only.

## Put it online with GitHub Pages (free)
1. Sign in at github.com (or create a free account).
2. Click the **+** (top right) → **New repository**. Name it e.g.
   `stock-order`. Set it to **Public**. Click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Drag in **index.html** (this file). Click **Commit changes**.
5. Go to **Settings** → **Pages** (left sidebar).
6. Under "Build and deployment", set **Source** to **Deploy from a branch**,
   pick branch **main** and folder **/ (root)**, click **Save**.
7. Wait ~1 minute, then refresh. The page shows your live URL, like
   `https://YOURNAME.github.io/stock-order/`.
8. Open that URL on your phone and **Add to Home Screen** so it opens like an app.

## Updating your item list later
Edit the `DATA = [...]` list near the bottom of **index.html** — each zone has a
name and a list of item names. Re-upload the file to the repo to update the site.

## Important notes
- Data is stored per-device in the browser. If you do stocktake on one phone,
  the par levels and numbers live on that phone. Use the same phone each time,
  or set par levels on each device once.
- Clearing your browser data for the site will erase saved numbers. The
  downloaded order files are your permanent record.
