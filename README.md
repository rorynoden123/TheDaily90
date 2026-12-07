# THE 90 — v1.0

A dependency-free football trivia website, designed for GitHub Pages. The live question bank starts completely empty. All styling, games and data structures are separate from your content.

## Publish on GitHub Pages
1. Create a new public repository (e.g. `the90`) at https://github.com/new. Initialise with a README if you want a main branch immediately.
2. Extract the downloaded ZIP. Open its contents, and upload the **individual files** into the repository root using Add file → Upload files. Do not upload the ZIP or the enclosing folder. If GitHub already has a README, overwrite it with this README or keep yours.
3. Commit the files to `main`. In Settings → Pages → Build and deployment, choose Deploy from a branch, `main`, `/(root)`, then Save.
4. Visit the URL shown in Settings → Pages once deployment completes (usually `https://YOUR-USERNAME.github.io/the90/`).
5. All five homepage areas work without questions; play is unavailable until configured.

## Adding questions (no coding)
Open `editor.html` from the footer of your published website (or append `/editor.html` to the site URL). The editor loads your published bank.

- Add a permanent question ID, prompt, and all accepted answers. Each answer line uses `Canonical name | 75 | alias one; alias two`. This is a syntax placeholder, not a real question. Rarity is an integer from 1 to 100, with 100 the rarest. Wrong answers score zero. Aliases are optional; capitalization and accents are normalized.
- Save the question. Repeat for every question you want. Existing questions can be edited; IDs are permanent. Use consistent canonical names across questions to prevent duplicate players in the XI.
- Choose a date, assign nine distinct IDs to Daily Match and/or all 11 XI position slots, and save each fixture separately. XI questions must be written so accepted names fit the position. Dates use Europe/London midnight for all users.
- Select at least 20 distinct question IDs for the shootout pool and save it.
- Export `question-bank.json`. In GitHub, upload the exported file at the repository root, replacing the original. Commit. Nothing else needs to change. If the browser adds `(1)` to the filename, rename it to exactly `question-bank.json` before upload.
- Do not change published fixtures or their answers after players start: their in-progress records remember IDs, not question snapshots. You can schedule future dates ahead of time.
- The editor is a public, local file builder, not an authenticated admin panel. It cannot write to GitHub or alter the live site without a repository commit. Save/export each session; unsaved drafts can be lost when closing the tab. Answers in a static site are visible to anyone inspecting the JSON; no anti-cheat.

## Modes
- Daily Match: nine questions, alternating attack/defence, attack starts. Attack rarity 65+ = goal; 45–64 = post; 1–44 = saved; 0 = missed. Defence 90+ = counterattack goal; 65–89 = save; 45–64 = block; below 45 = concede. No randomness; the same answers produce identical results for everyone. These thresholds can be tuned in `engine.js`.
- Daily XI: 4–3–3, choose slots in any order, one answer per slot, no duplicate canonical player. Rating = rarity sum / 11. Skipped/invalid/duplicate = 0.
- Shootout: two people share one device. Alternating taker and keeper, same question per kick, hidden first answer, correct rarer taker wins; equal rarity = save. Best of five kicks each, early clinch, then paired sudden death up to ten kicks each, draw if still equal. Uses 20 distinct random IDs from the pool. In-progress shootouts are not saved across refresh; completed ones are.
- Leaderboard: personal daily bests only. My Club: local name, results, streak and stats, backup/restore. Local storage remains across GitHub content updates if site origin stays the same and browser data is not cleared. Back up your stats first.
- Remote multiplayer, live answer frequencies, login, shared leaderboards and anti-cheat require a backend (e.g. Supabase or Firebase); not implemented in this release.

## Files
`index.html` homepage and app shell; `style.css` all design; `engine.js` rules and validation; `app.js` games and stats; `question-bank.json` all content; `editor.html` and `editor.js` visual editor. `README.md` instructions.

## Local testing
With Python installed, from this folder run `python -m http.server 8000` and open http://localhost:8000. Do not double-click index.html: browsers may block JSON fetch from file://. `node test-engine.js` runs the rule tests if Node.js is installed.
