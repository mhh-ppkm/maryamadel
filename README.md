# MarYamAdel

A fun English crossword game for kids, built from Scrabble tiles. Mimi the talking tile guides the player through Easy, Medium and Hard levels, each with hearts, points and stages that get harder as you go. It installs on a phone like an app and works offline after the first visit.

## How the game works

- **1 to 4 players:** choose 1, 2, 3 or 4 players (or teams) on the home screen and type their names. Players share one phone and take turns, one word per turn. A right word gives that player its points, a wrong word costs that player a heart and passes the turn. A player with no hearts sits out until the next round. Every round gives new words. Tap Home or Finish game to see the ranking, with each player's right and wrong words, percentage correct and a level (Word master, Very good, Getting there, Keep practising).

- **Hearts:** a wrong word costs one heart. Easy starts with 5, Medium with 4, Hard with 3. Clearing a stage gives one heart back. With no hearts left, the player retries the same stage.
- **Points:** each word scores its Scrabble tile values (×1 Easy, ×2 Medium, ×3 Hard). Clearing a stage adds a stage bonus (10 × stage) and a hearts bonus (5 per heart left).
- **Stages:** every stage adds more words and more trick tiles. Progress and best scores are saved on the device.
- **New questions every attempt:** the game keeps a list of words each player has already seen on each level and only draws new ones. Every word also has two different clues, picked at random. Easy has 64 words, Medium 64 and Hard 60; once a player has seen them all, the list starts over.
- **Hints:** 2 per stage on Easy and Medium, 1 on Hard.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game |
| `manifest.webmanifest` | App name, colours and icons for phone install |
| `sw.js` | Service worker for offline play |
| `icons/` | App icons (192, 512, maskable, Apple touch) |

## Upload to GitHub Pages

1. Create a new public repository, for example `maryamadel`.
2. Click **Add file → Upload files**, drag in everything from this folder including the `icons` folder, then commit.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute or two the game is live at `https://<your-username>.github.io/maryamadel/`.

## Install on a phone

- **Android (Chrome):** open the link and tap **Install** at the top, or Chrome menu → *Install app*.
- **iPhone / iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

## Updating

After changing `index.html`, change `CACHE` in `sw.js` (for example `maryamadel-v2`) so installed phones pick up the new version.
