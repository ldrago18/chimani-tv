# चिमणी · Midnight Radio & नेझुको TELEVISION — v24

> **Brand Hierarchy:** **चिमणी** stays the glowing signature soul of the site. **नेझुको TELEVISION** (*“Your Little Window to Another World.”*) is the restored vintage wooden CRT television experience.

Extract directly to root (no wrapper folder, zero build step) and deploy to Netlify or test locally over HTTP.

---

## Changelog (v36 → v37 — Wallpaper Path Fix)

1. **Fixed blank wallpaper URLs:** Updated inline `--layer-phone`, `--layer-wide`, and `--tv-art` paths in `js/app.js` to include `../` so CSS custom properties evaluated inside `css/styles.css` resolve to `/assets/` instead of `/css/assets/`.
2. **Service Worker bumped:** `chimani-tv-v36` → `chimani-tv-v37`.

---

## Changelog (v35 → v36 — Bugfix & Desktop Polish)

1. **Deduped live YouTube playlist polling (`चिमणी’s Collection`):** `js/audio-engine.js` now fires `onPlaylistIds` only when the playlist ID or track list actually changes (with a matching guard in `js/app.js`), eliminating twice-per-second `localStorage` writes and Songs list rebuilds during playlist playback. Also prevented unnecessary `updateNowPlaying` calls when oEmbed metadata matches what is already displayed.
2. **Recentered Moon Rings for all 8 stations:** Fixed the off-center `hindi90s` (Wolf & Temple) Moon Ring (`[0.478, 0.311, 0.149]` phone / `[0.489, 0.163, 0.089]` wide) and tightened `chimani` (Orchid Garden), `anime` (Torii Shrine), `trending`, `evergreen`, `chill`, and `mine` rings onto exact lunar rims.
3. **Seamless desktop widescreen wings (zero seams, zero mirrored characters):** Rebuilt the 6 new `wide-*.webp` files using row-matched replicated-edge atmospheric blur with wide cosine-smoothstep feathering — removing both the vertical contrast edges from v35 and any duplicated moons/characters.
4. **Top scrim for `Orchid Garden` (`data-wp="chimani"`):** Added a deeper top gradient scrim in `css/styles.css` (when not storming) so the white `चिमणी` masthead stays readable over the large bright moon.
5. **Station wallpaper sync on `Sync YT` & playlist rows:** Clicking `Sync YT` or a YouTube Music row inside a peeked station now crossfades smoothly into that station's wallpaper.
6. **Service Worker bumped:** `chimani-tv-v35` → `chimani-tv-v36`.

---

## Changelog (v34 → v35 — 8 Station Wallpapers Edition)

1. **Unique wallpaper for all 8 Radio stations:** Added 6 cleaned, watermark-free station scenes (`trending`, `evergreen`, `chill`, `chimani`, `mine`, `anime`) alongside the original `hindi90s` (Wolf & Temple) and `marathi` (Misty Veranda) artwork, each with a `756×1344` phone WebP and a `1344×756` desktop WebP (full scene framed in center with feathered midnight ambient side wings so characters and the moon are never cropped).
2. **Smooth crossfade + Auto station sync:** Added dual-layer `#sceneLayerA` / `#sceneLayerB` crossfades (`0.72s`) and switched **More → Wallpaper** to **Auto (matches station)** by default, with one-tap cycling to pin any of the 8 scenes manually.
3. **Aligned Moon Rings for every scene:** Measured and mapped `(moonX, moonY, r)` coordinates for all 8 phone + desktop pairs inside `js/visualizer.js`.
4. **Fixed bouncing song title in चिमणी’s Collection:** Guarded `.swap` animation replays in `js/app.js` using `trackKey(t)` and stopped redundant 500 ms `onVideoInfo` polling callbacks in `js/audio-engine.js`.
5. **Fast first load (`chimani-tv-v35`):** Core shell and the two primary scenes stay precached in `sw.js`, while the 6 additional station wallpapers cache automatically on first visit via the `/assets/` runtime cache.

---

## Changelog (v23 → v24)

1. **Offline wallpaper coverage fixed:** The service worker now pre-caches all four Radio wallpapers (`phone-scene`, `phone-veranda`, `wide-scene`, `wide-veranda`). Previously, the offline shell omitted these backgrounds, so the Radio environment could lose its intended artwork after a fresh offline launch.
2. **More resilient installation caching:** Shell assets are cached independently with `Promise.allSettled`; one failed asset no longer aborts the entire shell cache population.
3. **Cache version bumped:** `chimani-tv-v23` → `chimani-tv-v24`, ensuring deployed clients replace the previous shell.
4. **Documented verification boundary:** JavaScript syntax, local asset references, HTML IDs and service-worker shell paths are checked; YouTube availability and device-specific playback still require live testing.

## Earlier changelog (v22 → v23)

1. **Dual Brand Hierarchy Preserved:**
   - **Radio mode:** Original glowing Devanagari **`चिमणी`** masthead (`#brandMasthead`, `Rozha One`, pulsating `.star-aura`, twinkling `.star-twinkle` sparkles, glow slider) is untouched.
   - **TV mode:** Subtle glowing **`चिमणी`** badge stays anchored in the top-left utility rail alongside the clock, while the cabinet showcases the engraved antique-brass **`नेझुको Television`** nameplate, warm amber pilot LED, and CRT welcome splash (**`नेझुको TELEVISION — Your Little Window to Another World.`**).

2. **Two Distinct Full-Screen Environments & Smooth Transitions:**
   - **Radio Mode:** Keeps all existing wallpapers (`phone-scene` / `wide-scene` / `veranda`), visualizers, rain/lightning/petals, `#glassDock` yellow-lit playbar, `#playbarTrio` animated dancing kittens, and all **98 verified music tracks** (`93` unique YouTube IDs).
   - **TV Mode (`#tvRoomStage`):** Dedicated cozy Japanese midnight room (`assets/tv-room-wide.webp` on landscape/desktop, `assets/tv-room-phone.webp` on portrait/mobile — clean, watermark-free artwork featuring Nezuko, Chimani the sparrow, the black wolf, warm *andon* lantern, moonlit shoji window, sakura branches, VHS stack, ceramic vase, and plum floral quilt). Includes subtle lantern flicker, golden drifting dust particles (`#tvDustCanvas`), CRT wall bounce lighting, film grain, and CRT power-on/power-off animations.

3. **Dedicated Retro TV Control Deck (`#tvDeck`):**
   - Replaces `#glassDock` **only** while in TV mode (Radio's playbar stays intact in Radio mode).
   - Displays **Channel Number**, **Channel Name**, availability badge, **Now Playing** title + verified duration (when known), **Next** programme preview, slim programme seek bar, **Favourite ★** toggle, **Power**, **CH − / CH +**, **Ep − / Ep +**, **Play / Pause**, **Surf** (Random Replay / Surprise Me), **Mute + Volume**, and **Guide**.
   - Fixed the v22 bug where the cabinet `Play` key toggled Radio audio while watching TV; cabinet buttons, `#tvDeck`, screen swipe, and keyboard shortcuts (`Space`, `M`, `F`, `G`, `J`, Arrow keys) are mode-aware and pause while modal dialogs are open.

4. **Independent India-First TV Engine (`js/tv-engine.js` & `config/tv-channels.config.js`):**
   - Completely separate `YT.Player` instance (`#tvProgramPlayer`) — never modifies or clears Radio's `#ytPlayer` queue.
   - **17 Default Playable Channels across 5 sections:**
     - **Cartoons (2):** *Tom & Jerry · CN India* (3 long-form uploads: `1h 30m`, `1h 00m`, `1h 28m`), *Mr Bean Animated* (2 full episodes, WildBrain Kids).
     - **Anime (2):** *JoJo’s Bizarre Adventure* (Muse India Hindi-dub playlist, 26 eps), *SHY* (Muse India Eng-sub playlist, 24 eps).
     - **Sitcoms & Comedy (3):** *Friends · Extended Mixes* (2 official compilations — explicitly labeled **Compilations Only, not complete episodes** + JustWatch India licensed link), *Hello Friends* (Zee TV Ep 1), *Flop Show* (Prasar Bharati Ep 1 `23m 33s` & Ep 4 `24m 38s`).
     - **Music TV (6, independent queues reusing `tracks.config.js`):** *90s Bollywood TV* (20), *Evergreen Gold TV* (18), *Marathi Moonlight TV* (28), *Trending India TV* (14), *Chill Nights TV* (16), *Anime OST TV* (2).
     - **Discovery (4):** *Mixed Cartoon Channel*, *Mixed Anime Channel*, *Random Replay*, *Late-Night Television*, plus *Surprise Me* shuffle button.
   - **12 Unpopulated Expansion Slots** (including *Pokémon* intentionally omitted pending a confirmed India-playable official full-episode source, *Looney Tunes*, *Scooby-Doo*, *Courage the Cowardly Dog*, *The Powerpuff Girls*, *Ben 10*, *Disney Classics*, *Ani-One India*, *Classic Anime & Movies*, *Retro Indian TV Ads*, *Old TV Idents & Bumpers*, *Classic Indian Sitcoms*) with **zero invented video IDs** and a built-in **`+ Link Playlist`** tool inside the Guide.
   - **Error / Fallback Slate (`#tvSignalSlate`):** When YouTube returns embed/region/removal errors (`100`, `101`, `150`, etc.), displays a retro CRT slate with **Next Programme**, **Open on YouTube ↗**, and **TV Guide** (no page refresh).

5. **Fixed Stale Service Worker Cache:**
   - Bumped `sw.js` from stale `chimani-radio-v21` to **`chimani-tv-v24`** and added `config/tv-channels.config.js`, `js/tv-engine.js`, `assets/icon-maskable-512.png`, and the 3 new TV room/splash WebP assets to pre-cache.

6. **Additive Storage (Zero Breaking Changes):**
   - Keeps all 24 existing v22 `localStorage` keys intact. Adds 7 TV keys: `nmr_tv_favorites_v23`, `nmr_tv_last_channel_v23`, `nmr_tv_custom_playlists_v23`, `nmr_tv_volume_v23`, `nmr_tv_muted_v23`, `nmr_tv_power_v23`, and `nmr_tv_ambient_v23` (favorites & linked playlists included in Backup/Restore JSON).

---

## Local Testing Instructions

YouTube embeds, `manifest.json`, and Service Workers require HTTP/HTTPS (do **not** double-click `index.html` over `file://`).

```bash
# Option 1: Python 3
python3 -m http.server 8000

# Option 2: Node.js
npx serve .
```

Open `http://localhost:8000` in Chrome, Brave, Edge, or Firefox (use DevTools responsive mode for `390×844` mobile and `768×1024` tablet checks).

---

## Deployment Instructions (Netlify)

1. Extract `nezuko-television-v24.zip` so `index.html`, `manifest.json`, `sw.js`, `assets/`, `config/`, `css/`, and `js/` sit directly at the folder root (no extra wrapper folder).
2. Drag and drop the extracted folder onto **Netlify Drop** (zero build step / static site).
3. On your phone or desktop, hard-refresh once (or close and reopen the installed PWA) so **`chimani-tv-v24`** replaces older cached assets.

---

## Keyboard Controls

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause active mode (TV in TV mode, Radio in Radio mode) |
| `T` | Switch smoothly between **Radio** and **नेझुको TELEVISION** |
| `G` | Open / close **TV Guide** |
| `↑` / `→` | Next TV channel (when in TV mode) |
| `↓` / `←` | Previous TV channel (when in TV mode) |
| `J` | **Surf** / Surprise Me (TV mode) |
| `F` | Toggle **Favourite ★** channel (TV mode) |
| `M` | Mute / unmute active mode |
| `N` / `P` | Next / Previous Radio song |
| `R` | Toggle Rain & Lightning (Radio mode) |
| `V` | Toggle full-screen Visualizer (Radio mode) |
| `S` | Open / close Radio Songs list |
| `Esc` | Close active dialog, sheet, or visualizer |

---

## Availability & Testing Note

Regional playback in India, embedding permissions, playlist auto-advance, and mobile background-audio behavior remain governed by YouTube, content publishers, and your browser. Official *Friends* entries are extended compilations, not complete episodes.
