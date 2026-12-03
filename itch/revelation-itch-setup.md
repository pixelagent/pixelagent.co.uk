# Setting up the itch.io page — *Revelation: Fallen*

A step-by-step guide to publishing **Revelation: Fallen** on
**<https://pixelagent.itch.io>**, from account setup to pressing *Publish*.

---

## Current gameplay screenshot

The main screenshot used on the site and ready to upload to itch.io:

![Revelation: Fallen — courtyard at dusk, tower, water pool and rising moon](../assets/images/games/revelation.webp)

> Source: `/Users/nigelmorris/AndroidStudioProjects/Revelation/revelation-fallen/test-results/mac-desktop-startup.png` (2560×1536, taken during the Mac desktop test run) — the image above is a gun-free crop of it (1227×688), and the full HUD frame (weapon viewmodel included) is kept as `assets/images/games/revelation-hud.webp` (1440×864) for itch.io screenshots and case-study use.

---

## 1. Asset checklist

| Asset | Size / format | Where it comes from |
| --- | --- | --- |
| Cover image | **630 × 500** JPG/PNG | Crop from the gameplay screenshot above, or compose from the app icon |
| Screenshot 1 | ≥ 1280 × 720 PNG/JPG | `revelation-fallen/test-results/mac-desktop-startup.png` |
| App icon / avatar | 1024 × 1024 PNG | `tmp-icon/revelation-1024.png` (also used for the `.icns`) |
| macOS build | ZIP of `Revelation ...-darwin-arm64` | Output of `./gradlew buildMacDesktop` |
| Windows build | `Revelation-Setup.exe` (downloader) | `npm run windows:build:downloader` |
| Optional: student web build | `Revelation-Student-Web.zip` | Existing release output |

Tips:

- Take extra screenshots for variety: one of **Level Forge**, one mid-puzzle with
  an Ember Imp visible, one of the map (`M` key). Press `Esc` to free the cursor
  for `⌘+Shift+4` captures.
- If you add an animated GIF, keep it small (roughly 2–3 MB) so the page loads fast.

---

## 2. Account setup (once)

1. Sign up at <https://itch.io/game-developers> — use the Pixelagent identity
   (logo from the site, Brighton, UK contact email).
2. Pick your username so your page becomes **`pixelagent.itch.io`**.
3. In *Settings → Profile*, add the Pixelagent logo as the profile banner and a
   short bio, and link `pixelagent.co.uk`.

---

## 3. Create the project

1. Go to the dashboard: <https://itch.io/game/new> (while logged in).
2. **Project name:** `Revelation: Fallen`
3. **Project URL:** `pixelagent.itch.io/revelation-fallen`
4. **Classification:** *Downloadable* (the desktop build).
   - Optionally create a second page later for the student web build as
     *HTML5* so it can be played in the browser.
5. **Release status:** *In development* until you're happy to go live, then
   switch to *Released*.
6. **Pricing:** *Free* or *No, donations optional* — then set **$0 minimum**
   if you chose "pay what you want".

---

## 4. Upload the builds

In the **Uploads** section of the project editor, click *Upload files*:

- **macOS:** upload the darwin-arm64 ZIP. Tick *This file will be downloadable
  by anyone*, and set the display name, e.g. `Revelation: Fallen — macOS (Apple Silicon)`.
- **Windows:** upload the downloader EXE, named
  `Revelation: Fallen — Windows x64`. Note in the description that it
  downloads assets on first launch and needs an internet connection the first time.
- Mark the primary files so itch shows the right download buttons per platform.

---

## 5. Cover, screenshots and page content

**Cover** — 630 × 500 exactly. A quick crop from the gameplay screenshot works:

1. Open `revelation-fallen/test-results/mac-desktop-startup.png`.
2. Crop to 630 × 500 centred on the weapon/level (or 1256 × 997 scaled down from 2560×1536).
3. Save as `revelation-cover.png` and upload under *Cover*.

**Screenshots** — upload 3–5 under *Screenshots*, starting with the one above.
Keep the original PNG (2560×1536) as the first image; itch scales it down and
uses it for social cards.

**Description** — paste this as a starting point:

```markdown
Revelation: Fallen is a first-person puzzle shooter built as a standalone
desktop app (macOS & Windows).

Solve shooting puzzles across generated levels, collect scrolls and hit your
objectives while Ember Imps hurl stones back at you.

* 🧩 Puzzle levels with multiple shot types
* 🛠️ **Level Forge** — build and share your own rooms in-game
* 🗺️ Metroidvania-style generated maps (`M` to open the map)
* 👹 Ember Imps populate every court

**Controls:** WASD move · Mouse aim · Click shoot · Space jump ·
`M` map · `Esc` frees the cursor for tools.
```

---

## 6. Metadata

- **Genre:** Puzzle / Shooter
- **Tags:** `fps`, `puzzle`, `first-person`, `level-editor`, `singleplayer`,
  `procedural`
- **Store page style:** pick a dark theme to match the game's mood.
- **Community:** enable *Comments*; enable *Community* forum only if you plan
  to moderate it.
- **Kind of project / platforms:** tick *Windows* and *macOS*.

---

## 7. Publish

1. **Visibility:** keep as *Draft* while uploading. Use *Restricted* (access
   key) if you want a closed beta first.
2. When everything checks out, set **Public** and press **Publish**.
3. Verify the live page in a private browser window: cover art, downloads,
   description and tags all render correctly.

---

## 8. Post-publish

- Add the itch.io button/banner to `games.html` next to the existing
  "Request source access" button for Revelation (the itch page doesn't exist
  yet, so the site currently links to source access only).
- Write a short **devlog** post ("Revelation: Fallen — first public build")
  — devlogs drive most itch.io traffic.
- Check *Analytics* after a week for views/downloads and tune the cover image
  if the click-through is low.
