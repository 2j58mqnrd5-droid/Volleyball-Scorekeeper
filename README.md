# Volleyball Scorekeeper

A free volleyball scoreboard and coaching board that runs in any browser on a phone, tablet or computer. No account, no install, no server. It works offline after the first visit.

## Features

- **Score:** tap a team to add a point. Rally scoring, win by two, serve tracking, timeouts, set and match results, Undo. Switch between the Scoreboard and a point-by-point Scoresheet with stats.
- **Logging what happened:** one-tap tags for the last point (kill, ace, block, opponent net, out, serve error, other) and the player number. Or tap **Talk** and say it, for example "Heat scored, opposing team net" or "Sharks kill number 7". **Log** lets you type or dictate the same thing, or pick it from buttons.
- **Team colors:** pick colors for each team, or upload a logo or jersey photo and the colors are picked for you.
- **Rotation:** roster with jersey numbers and positions. 5-1 and 6-2 systems, libero handling, drag and drop lineups, and rotation assistance (who serves next, where the setter is, front-row hitters).
- **Strategy:** one-screen court board with a coverage zone for each player. Show the whole team or one player, resize zones by dragging or with buttons, see court coverage and gaps, place a ball, and draw straight or curved arrows for movement.
- **Bracket:** single-elimination bracket with byes. Import teams from a link (CSV, JSON or a published Google Sheet) or paste them in, keep a photo of your bracket sheet beside it, and play matches straight from the bracket.

Everything is saved on your device.

## Use it

Open the site address in any browser.

- **iPhone or iPad:** open it in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, then menu, **Install app** (or **Add to home screen**).
- **Windows, Mac or Chromebook:** open it in Chrome or Edge, then click the install icon in the address bar.

Voice uses the browser's built-in speech recognition. It works in Safari and Chrome tabs, needs the microphone permission, and may not work in a Home Screen app on iPhone. If it does not, use **Log** and the keyboard microphone.

## Put your own copy online with GitHub Pages

1. Create a new public repository on GitHub and upload all the files in this folder.
2. In the repository, go to **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and save.
4. After about a minute the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`. Share that link.

## Run it on your own computer

Open `index.html` in a browser. To install it as a desktop app, serve the folder first, for example `python -m http.server 8080`, then open `http://localhost:8080`.

## Files

`index.html` is the whole app. `sw.js` and `manifest.webmanifest` make it installable and available offline. The PNG files are the app icons.


## Strategy and roster extras
- **Reset / Undo** on the Strategy tab returns the current view to its original positions; Undo brings your board back.
- **Setups**: 6 save slots per team, each storing serve receive, defense, free ball, ball placement, arrows and notes.
- **Labels**: put your own text (S, OH, MB...) on any token, or show roster positions instead of numbers.
- **Rotation tab**: tap an empty court spot to add a player; **Roster > Saved teams** saves and loads whole teams.
- **Full roster**: Roster > Paste full roster adds a whole team at once (one line each, like 7 Ann S).
- **Substitutions**: drag or tap a bench player onto a court player. It counts toward the set's 6 subs, shows as Subs n/6 above the bench and is logged in the scoresheet. Libero switches stay automatic and are not counted.
- **More score types**: Kill, Ace, Block and Opp error on each team, and More for Tip, Set over (setter dump) and Bump over. Voice and typed logging understand them too (for example: Home setter dump number 4).
- **Home page**: opens first with the Own the Rally campaign hero, a Resume button for a match in progress, and cards that jump to Score, Rotation, Strategy and Bracket.
- **Black and red theme** across every tab.
- **On-court sheet**: tap the mini court on a team panel to see who is on court, the libero swap, the current and next server and the sub count, and to sub from the bench in two taps.
- **Status chips** on each team: rotation (R1-R6), SET PT, MATCH PT and scoring runs.
- **Scored by** row: tap a jersey number to credit the last point. Share result sends the summary.

## Redesign
- **Score**: icon play buttons, momentum ticks for the set, glowing set and match point, a dock with a big Talk button.
- **Rotation**: a real court with net and attack line, role-colored players, a rotation stepper and a bench rail.
- **Strategy**: icon toolbar, six one-tap setup slots (tap to load, tap an empty slot to save, hold to overwrite), Reset with Undo.
- **Bracket**: swipeable rounds, one-tap winners, progress bar, champion banner and a setup sheet.
- **Scoresheet**: one screen with set tabs, a compact point strip, +1 buttons with lineup and sub shortcuts, and a stats table by set with totals.

## Storage, backup and sharing

- Data lives in your browser on your device. The app asks the browser to protect it from automatic clearing.
- Setup, Backup and share: full backup (export or import a file), a "last backed up" reminder, rosters or play-by-play as CSV spreadsheets, and a printable match report (save as PDF from the print dialog).
- Share match (icon in the Sheet view) makes a link and QR code that opens a read-only snapshot of the scores and stats on another phone. Nothing is uploaded: the match is encoded inside the link.
- The QR code uses [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT license), included in `index.html`.
