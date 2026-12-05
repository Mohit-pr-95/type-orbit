# Type-orbit : modified garden

An interactive generative typography playground where letters sprout procedural art as you type—built with plain HTML, CSS, Canvas 2D, and vanilla JavaScript with zero build step.

Modified and rebuilt from **[Type Garden](https://type-garden.vercel.app)** by **Akshat Agarwal** (originally authored for Claude Design), with a second original **`Orbit`** typography and animation style added by **Mohit Singh (`mohit-pr-95`)**.

---

## Styles

### 1. Garden *(original concept)*
- **Typeface**: `Playfair Display` Bold (Google Fonts, used in place of the commercial GT Ultra Fine).
- **Procedural Art**: Curved stems, thorns, leaves, layered roses, and weaving word bridges that grow out of each letter.
- **Interactions**: Cursor-reactive lean, hand-drawn frame-boil jitter, click-to-spawn butterflies that perch on roses, and double-click to plant a fading rose.

### 2. Orbit *(added by Mohit Singh · `mohit-pr-95`)*
- **Typeface**: `Syne` ExtraBold (`800`) styled with dual-layer chromatic typography—an offset outline shadow paired with a crisp foreground fill and highlight rim.
- **Procedural Art**: Spring-pop letter entrances, tilted elliptical orbital ribbons that weave behind and in front of letterforms, continuously orbiting satellites, oscillating harmonic wave bridges between letters, and 4-point starbursts.
- **Interactions**: `Space` snaps the trailing kinetic whip and blooms a starburst halo, clicking spawns a trailing comet (which also replaces the butterfly in Poster mode's *Visitor* preset), and double-clicking plants a spinning multi-star supernova.

---

## Features & Controls

- **Type Mode**
  - **Type** letters to grow stems/roses (`Garden`) or orbital ribbons/starbursts (`Orbit`).
  - **`Space`** cuts the current word's garden/arc and starts a new word.
  - **`Backspace`** withers the last letter.
  - **`Enter`** clears the canvas.
  - **Click / Tap** anywhere on the canvas to spawn a butterfly (`Garden`) or comet (`Orbit`).
  - **Double-Click / Double-Tap** to plant a fading rose or supernova.
  - **Export**: Download the live canvas as **PNG** (`Ctrl/Cmd + S`) or **SVG** (`Ctrl/Cmd + Shift + S`).
- **Poster Mode**
  - Live **1080 × 1080** square loop preview with editable **Words**, **Style** (`Garden` / `Orbit`), and **Regrow** seed reshuffle.
  - **7 Motion Presets**: `Breathe` (3s), `Grow & wither` (6s), `Typed` (5s), `Gust` (4s), `Reach` (6s), `Scatter` (6s), and `Visitor` (7s).
  - **10 Color Palettes**: `Rose noir`, `Paper`, `Midnight`, `Citrus`, `Orchid`, `Moss`, `Tomato`, `Butter`, `Blush`, and `Mono`.
  - **Loop Export**: Export directly as **MP4 / WebM** (`MediaRecorder`) or **PNG frames (.zip)** at 30 fps.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Markup** | Semantic HTML5 (`index.html`), Canvas 2D surfaces, hidden `<input>` bridge for mobile & IME composition |
| **Styling** | Plain CSS3 (`style.css`), CSS custom properties, responsive coarse-pointer & `visualViewport` keyboard rules |
| **Logic & Rendering** | Vanilla ES6+ JavaScript (`script.js`), `requestAnimationFrame` loop, seeded PRNG, spring physics, cubic Bézier & quadratic path smoothing |
| **Typography** | [Google Fonts](https://fonts.google.com/) — `Playfair Display` (700), `Syne` (800), and `DM Mono` (400, 500) |
| **Export & Presence** | Canvas `toBlob`, inline SVG path/text serializer, `MediaRecorder` + `captureStream`, built-in zero-dependency CRC32 `.zip` builder, and `BroadcastChannel` for local multi-tab cursors |

No frameworks, bundlers, or package managers are required.

---

## Project Structure

```text
typeGarden/
├── index.html   # App shell, Type & Poster UI, Google Fonts links
├── style.css    # Layout, responsive mobile/touch styling, palette & poster panel styles
├── script.js    # TypeGarden engine (Garden & Orbit generators, Canvas/SVG renderers, exporters)
└── README.md
```

---

## Setup & Running Locally

No installation or build step is needed.

1. **Clone or download** this repository:
   ```bash
   git clone <your-repo-url>
   cd typeGarden
   ```
2. **Run in your browser**:
   - **Option A — Direct open**: Double-click `index.html` (or open it in Chrome, Edge, Firefox, or Safari).
   - **Option B — Local server** *(recommended)*:
     ```bash
     python -m http.server 8080
     ```
     Then visit `http://localhost:8080`.
   - **Local multi-tab presence test**: Open `http://localhost:8080/?tglocal` in two browser tabs to see live peer cursors and shared planted roses/supernovas via `BroadcastChannel`.
   - *(Note: An internet connection is needed on first load to fetch `Playfair Display`, `Syne`, and `DM Mono` from Google Fonts.)*

---

## Credits

- **Original Type Garden**: Created by **Akshat Agarwal** ([type-garden.vercel.app](https://type-garden.vercel.app)).
- **Modified Rebuild & `Orbit` Design**: **Mohit Singh (`mohit-pr-95`)**.
