<img src="assets/icon.svg" width="64" height="64" alt="">

# 2D Pixeled Studio

**Play it here:** https://mayadafarag341-bot.github.io/game-studio/

<img src="assets/qr-code.png" width="220" alt="QR code that opens the game">

A cozy 2D game set inside a game development studio office. Or open `index.html` in a browser to play: it is one file and needs no build step. It works on computers and phones.

## How to play

- **Computer:** walk with **W A S D**, the **arrow keys**, or by clicking the floor. **Right-click** a teammate (or press **E** next to one) to open their job card.
- **Phone:** drag anywhere on the office to use the touch joystick, or tap the floor to walk there. Tap a teammate to open their job card, or press the **Talk** button when you are close. Mini games fill the screen. Turn the phone sideways for a bigger view.
- The office is wider than the screen and scrolls as you walk.
- Each teammate gives a short, simple talk out loud about their job, the skills it needs and the tools they use, using the browser's text-to-speech. Then they ask you a question about the job with 4 answers. It changes each visit, and some questions check that you listened to the skills and tools they named. Answer it right to unlock their mini game (a wrong answer just lets you try again). Tap **More about this job** on the card for a normal day, how to become one, and a fun fact. Turn voices off with the **Voice** button.
- Every teammate has their own mini game worth up to 3 stars (45 in total).
- **Goal:** win at least 1 star in all 15 games (15 of the 45 stars) to complete the studio. Then try for all 45.
- Tap the studio name at the top to rename the studio. Tap a teammate's name on their card to rename them.

## Extras

- **Decorations:** stars unlock new things in the office: a neon sign (3 stars), an aquarium (6), beanbags (9), a jukebox (15), a big screen TV (22), a golden statue of you (33) and a legendary studio sign (45).
- **Pixel the office cat** wanders around, naps, and sometimes follows you. Click or tap Pixel (or press **E** nearby) to pet them.
- **Daily challenge:** each day one teammate is marked with a gold ring. Reach their 2-star score that day to grow your streak.
- **Trophies:** 12 trophies to collect, such as *Job expert* for answering all 15 job questions, shown under the team list. Tap one to see how to earn it.
- **Music:** chiptune background music, off by default. It gets quieter while someone is talking.
- Mini games pause when you switch apps. Phones give a small vibration on hits and misses.
- **Reset progress** (press it twice) erases stars, trophies and the daily streak.

## Install it on a phone

The game is also a small installable web app (`manifest.webmanifest`, `sw.js` and the icons in `assets/`). Host the folder on any HTTPS site, for example GitHub Pages, open it on the phone, and choose **Add to Home Screen** (Safari) or **Install app** (Chrome). It then opens full screen and works offline.

## The team and their mini games

| Teammate | Job | Mini game |
| --- | --- | --- |
| Layla Haddad | Animator | Keyframe timing: tap as the playhead crosses each keyframe |
| Zayd Al-Amin | Game developer | Bug squash: tap the bugs before they crawl off the code |
| Mira Kowalski | 2D / 3D artist | Pixel copy: repaint a small sprite on the big grid |
| Tariq Mansour | Sound designer and composer | Sound memory: repeat a growing sequence of tones |
| Kenji Park | UI / UX designer | UI stack: drop sliding menu panels so they stack neatly |
| Yasmin Noor | Narrative designer | Story order: tap four story moments from beginning to end |
| Nour Hassan | Concept artist | Shape language: tap only the sketches that match the art style |
| Lucas Moreau | Technical artist | Asset pipeline: catch good art files in the engine and dodge broken ones |
| Hana Sato | Game designer | Playtest run: jump over crates and bugs in an endless runner |
| Idris Bello | QA tester | Spot the glitch: find the slime with the slightly different colour |
| Omar Farouk | Level designer | Level builder: place blocks to make a path from the hero to the flag |
| Rami Aziz | Community manager | Fast replies: type the answers to player messages |
| Priya Nair | Data analyst | Chart questions: read a chart of players per day and tap the right answer |
| Adam Khalil | Studio director | Keep it balanced: keep four teams' budgets from running out |
| Sofia Rossi | Localization specialist | Say hello: match a greeting to the flag of its country |

Progress, settings, the studio name and teammate names are saved in the browser's local storage.

## Adding a teammate

Add an entry to `TEAM` in `index.html` (look, position, job text, and a `game` key), add a station for them to `OBJ`, then add a matching entry to `GAMES` with `title`, `how`, `unit`, `dur`, `th` (star thresholds) and its `init`, `update`, `draw` and input handlers. Keep a game's own data off the engine's fields (`st`, `score`, `time`, `t`, `fx`, `et`, `msg`, `paused`).
