# Ֆիզիկայի Լաբորատորիաներ

Interactive physics simulations for the classroom, published as one static website.
**Every page is one self-contained HTML file.** Its CSS is in a `<style>` block in `<head>`, and its JavaScript is in `<script>` blocks: a small theme script in `<head>` and the page script at the end of `<body>`.
Nothing is shared between pages except `assets/img/favicon.svg`. Editing one simulation cannot break another, and there is no build step and nothing to install.

## Running locally

**Double-click `index.html`** and it works offline, also on `file://`. Edit a page's `index.html` and reload. Alternatively serve the folder over HTTP:

```sh
# any one of these, run inside site/
python -m http.server 8000        # → http://localhost:8000
npx serve .
```

`serve.py` is a standard-library Python server for hosting (`python serve.py --host 0.0.0.0 --port 80`). It serves the site at `/` and also at `/Physics_lab/`, as on GitHub Pages.

You can also open `site/index.html` in VS Code and click **Go Live** (Live Server extension).

To deploy, upload the `site/` folder as-is to any static host (GitHub Pages, Netlify, a school server).

## Structure

```
site/
├── index.html                 Home page: list of sections (name → section page, arrow → expand labs)
├── section.html               Section page (?id=<section id>): that section's labs + back link
├── assets/img/favicon.svg     Also used by the page scripts to find the site root
├── serve.py
└── sims/
    └── <section>/<sim-id>/
        └── index.html         The whole simulation: markup, <style>, <script>
```

Sections: `mechanics`, `waves`, `molecular`, `electrodynamics`, `optics`, `relativity`, `quantum`, `nuclear`.

Each page's `<style>` and `<script>` started as one copy of the same design system and helper library. The `/* assets/css/… */` and `// assets/js/…` comments inside them mark the former file each part came from. Since every page has its own copy, a change to the look or to a helper (header, tabs, sliders …) affects only that page. To change something on every page, edit each page.

## Adding a simulation

Step-by-step guide in Armenian: [ADDING_A_LAB.hy.md](ADDING_A_LAB.hy.md).

1. Copy an existing sim folder (e.g. `sims/optics/thin-lens/`) to `sims/<section>/<id>/`, then change its markup and its page script (the part after the `// sims/…/main.js` comment).
2. Set `data-sim="<id>"` and `data-section="<section>"` on `<body>`.
3. Add a row `[id, section, title, summary]` to the `SIMS` list (`// assets/js/catalog.js` part) in **`index.html` and `section.html`**. Optionally add a card picture under the same id in their `// assets/js/thumbs.js` part.
   The header breadcrumbs and prev/next links of a sim page use the copy of the list inside that page, so add the row there too if you want the new sim in their prev/next links.

## Adding a section

1. Append `{ id, title, blurb }` to `sections` in the catalog part of `index.html` and `section.html` (and of any sim page in that section).
2. Give it an accent color in the `/* assets/css/tokens.css */` part of the `<style>` of those pages:
   `[data-section="<id>"] { --accent: var(--blue); }`. Use a palette variable so it adapts to both themes.

## Page template

```html
<!DOCTYPE html>
<html lang="hy">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Վերնագիր · Ֆիզիկայի Լաբորատորիաներ</title>
  <link rel="icon" href="../../../assets/img/favicon.svg" type="image/svg+xml">
  <script> /* applies the saved/system theme before first paint */ </script>
  <style> /* all CSS of this page */ </style>
</head>
<body data-sim="<sim id>" data-section="<section id>">
  <header data-shell="header"></header>
  <main class="page">
    <header class="sim-head">
      <h1 class="sim-title">…</h1>
      <p class="sim-subtitle">…</p>
    </header>

    <!-- optional: <div class="tabs" role="tablist" id="tabs">…</div> -->

    <div class="sim-layout">
      <section class="stage">
        <div class="canvas-wrap"><canvas id="cv"></canvas> <!-- overlays --></div>
        <!-- optional readouts / charts -->
      </section>
      <aside class="panel"> <!-- .group blocks --> </aside>
    </div>

    <section class="explain"> <h2>…</h2> <p>…</p> </section>   <!-- optional theory text -->
  </main>
  <footer data-shell="footer"></footer>
  <script> /* all JavaScript of this page */ </script>
</body>
</html>
```

`data-section` on `<body>` sets `--accent` for the whole page: slider thumbs, values, active buttons and tabs.

## Components

The class names are defined in the `/* assets/css/components.css */` part of each page's `<style>`. Use them in place of custom styles.

```html
<!-- Panel group -->
<section class="group">
  <h2 class="group__title">Պարամետրեր</h2>
  …
</section>

<!-- Slider with live value: bindRange('mass', { format: v => v.toFixed(1), onInput }) -->
<div class="field">
  <label class="field__label" for="mass">Զանգված m</label>
  <output class="field__value" for="mass"></output>
  <input type="range" id="mass" min="1" max="10" step="0.5" value="2">
</div>

<!-- Select: bindSelect('mat', { onChange }) -->
<div class="field">
  <label class="field__label" for="mat">Միջավայր</label>
  <select class="select" id="mat">…</select>
</div>

<!-- Checkbox: bindCheckbox('trail', { onChange }) -->
<label class="check"><input type="checkbox" id="trail" checked> Հետագիծ</label>

<!-- Buttons -->
<div class="btn-row">
  <button class="btn" id="playBtn"></button>                 <!-- bindPlayPause('playBtn', …) -->
  <button class="btn" id="resetBtn">↺ Վերագործարկել</button>
</div>
<button class="btn btn--primary btn--block">…</button>
<!-- .btn is inline-flex: wrap mixed text like "f<sub>n</sub>-ի վրա" in one <span> -->
<button class="btn"><span>↪ Սահել f<sub>n</sub>-ի վրա</span></button>

<!-- One-of-many choice: bindSegmented('charge', { onChange }) -->
<div class="segmented" id="charge" role="group" aria-label="Լիցք">
  <button data-value="1" aria-pressed="true">e</button>
  <button data-value="2">2e</button>
</div>

<!-- Any control can take its own accent: add .tint and set --accent inline -->
<div class="segmented tint" style="--accent: #e0675a" id="lb1-surface">…</div>

<!-- Tabs: bindTabs('tabs', { onChange, hash: true }) -->
<div class="tabs" role="tablist" id="tabs">
  <button role="tab" data-tab="a" aria-controls="panel-a" aria-selected="true">Ա</button>
  <button role="tab" data-tab="b" aria-controls="panel-b">Բ</button>
</div>
<div id="panel-a">…</div>
<div id="panel-b" hidden>…</div>

<!-- Stats -->
<dl class="stats">
  <div class="stat"><dt>Պարբերություն T</dt><dd id="period">—</dd></div>
</dl>

<!-- Text boxes -->
<div class="formula"><b>1/d + 1/f = 1/F</b><br>բացատրություն</div>
<div class="callout">…</div>
<p class="hint">Small explanatory note. Add .hint--ok / .hint--warn for status colors.</p>

<!-- Canvas overlays -->
<div class="canvas-wrap canvas-wrap--grab">    <!-- or --crosshair -->
  <canvas id="cv"></canvas>
  <ul class="legend legend--tl">            <!-- or --tr -->
    <li><i class="legend__dot"  style="--c: var(--coral)"></i>արագություն</li>
    <li><i class="legend__line" style="--c: var(--amber)"></i>ճառագայթ</li>
  </ul>
  <span class="canvas-hint">Քաշեք՝ պտտելու համար</span>
</div>

<!-- Readout cards under the canvas -->
<div class="readouts">
  <div class="readout">
    <div class="readout__title"><i class="swatch" style="--c:#c14a3a"></i>Կարմիր զատիկ</div>
    <div id="r1"></div>
  </div>
</div>

<!-- Small chart canvas -->
<canvas class="chart" id="msd"></canvas>
<p class="chart-caption">…</p>
```

## JavaScript conventions

- Every page script is one classic script wrapped in `(() => { … })()`, so nothing leaks into the global scope. The helpers below are plain functions defined earlier in the same script.
- **Canvas.** Use `fixedCanvas(el, w, h)` when the physics runs in fixed pixel coordinates. Use `fluidCanvas(el, { height: w => …, onResize })` when the drawing adapts to the width. Draw in logical units; the DPR scaling is already handled.
- **Animation.** Use `startLoop((dt) => { … })`, where `dt` is in seconds and clamped to 0.05.
- **Input.** Use `onDrag(view, { start, move, end })` for mouse and touch (pointer events).
- **Canvas colors and fonts.** Take them from `COLORS` / `font()` in `theme.js` so canvases match the UI. Simulation-specific colors (e.g. a red ladybug) can stay local constants.
- **Themes.** The site has a dark and a light theme (`<html data-theme>`; toggle in the header, saved in `localStorage`, system setting by default). `COLORS` is updated in place when the theme changes, so read it at draw time. For a sim-local palette use `const C = themed((light) => ({ … }))`. Canvases that only draw on input must also call `onThemeChange(draw)`. A canvas that has to stay dark in both themes (light on black, as in wave optics) gets `class="canvas-wrap canvas-wrap--dark"` and imports `DARK` in place of `COLORS`.
- **Language.** All visible text is Armenian (`lang="hy"`).
