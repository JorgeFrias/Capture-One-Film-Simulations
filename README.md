# Capture One Film Simulations (Modernized Layered Pack)

A modernized, organized, **Engine `1300` Adjustment Layer** edition of the 586 LoloChristen / VSCO film styles for Capture One 16+, tuned for modern high-resolution sensors (such as 40MP Fujifilm X-Trans V) and compatible with any camera supported by Capture One.

## What's Inside

- **`_Base Curves/`** — 5 camera-agnostic 1-click base tone curves (`Film Standard`, `Film Extra Shadow`, `Film High Contrast`, `Linear Response`, `Auto`).
- **`_Film Grain/`** — 7 modular film grain presets tuned for modern high-resolution sensors (including `00 Grain Off`).
- **`_Utilities/`** — Stackable helper Adjustment Layers (starting with `01 Skin Tone (Warm & Even)` to counter cool/magenta skin casts in open shade).
- **`Agfa/`, `Fuji/`, `Ilford/`, `Kodak/`, `Polaroid/`, `PX/`** — All **586** film styles organized into **73** individual film stock folders with clean numbered short labels (`01 Base`, `02 - -`, `03 -`, `04 +`, …) so Capture One's Styles menu stays compact and properly sorted.

---

## Installation

Clone (or download and unzip) this repository directly into your Capture One Custom Styles folder:

- **macOS:**
  ```bash
  cd ~/Library/Application\ Support/Capture\ One/Styles
  git clone https://github.com/JorgeFrias/Capture-One-Film-Simulations.git "Film Styles - Lolochristen (Layered)"
  ```
- **Windows:**
  ```powershell
  cd "$env:LOCALAPPDATA\CaptureOne\Styles"
  git clone https://github.com/JorgeFrias/Capture-One-Film-Simulations.git "Film Styles - Lolochristen (Layered)"
  ```

Then:
1. Restart Capture One.
2. In the **Styles and Presets** tool, click the **`...`** menu in the top-right corner and enable **`Stack Styles`** so you can combine `_Base Curves` + any Film Style + `_Film Grain`.

---

## Recommended 5-Step Editing Workflow

### 1. Set Base Exposure & White Balance (Background)
On the **Background** layer, balance **Exposure**, **White Balance**, and **Highlight / Shadow Recovery** first. These layered styles never touch Exposure, White Balance, Sharpening, or HDR recovery, so your base edits stay intact.

### 2. Prep Your Base Curve (`_Base Curves`)
Open **`_Base Curves`**:
- **`01 Film Standard`** — Best default neutral baseline for third-party film styles (prevents double-grading on top of an in-camera Fujifilm Film Simulation).
- **`02 Film Extra Shadow`** — Opens up deep shadows for harsh sunlight or backlit scenes.
- **`03 Film High Contrast`** — Punchier neutral starting point.
- **`04 Linear Response`** — Flat maximum-dynamic-range canvas for manual tone mapping.
- **`05 Auto (In-Camera Sim)`** — Switches back to whatever Fujifilm Film Simulation was used in-camera.

> **Works on any camera:** `_Base Curves` presets only set `FilmCurve` and omit `ICCProfile`, so Capture One automatically maps the curve to any camera (Fujifilm, Sony, Canon, Nikon, Leica, etc.) while keeping that camera's native ICC profile (`ProStandard` or `Generic`).

### 3. Audition by Hovering, Then Click One Film Style
Expand any film stock folder (e.g. `Kodak ▸ Gold 200` or `Fuji ▸ Velvia 50`):
- **Hover** your cursor down `01 Base`, `02 - -`, `03 -`, `04 +`, `05 ++` to live-preview each look without adding layers.
- **Click** once to apply. It creates a self-named 100%-filled Adjustment Layer (e.g. **`Kodak Gold 200 (+)`**) in the **Layers** panel.
- To swap to a different film stock while `Stack Styles` is enabled, delete the previous film layer in the **Layers** panel before clicking a new one.

### 4. Dial in Layer Opacity
Each layered style starts at **`70%` Opacity** by default so it lands naturally out of the box—push it up to `100%` for full intensity or pull it down to `30–50%` for a subtle color tint. Toggle the layer visibility for instant Before/After checks, or mask the grade off skin tones or skies.

### 5. Add Optional Grain (`_Film Grain`)
Open **`_Film Grain`** and pick a grain profile suited to your stock:

| Preset | Grain Type | Best Paired With |
| :--- | :--- | :--- |
| `00 Grain Off` | Soft (`0`) | Instant grain reset |
| `01 Micro Slide (ISO 50-100)` | Tabular | Velvia 50, Provia 100F, Ektar 100 |
| `02 Soft Portrait (ISO 160-200)` | Soft | Portra 160, Gold 200, Fuji 160S |
| `03 Classic 35mm (ISO 400)` | Soft | Portra 400, Fuji 400H, UltraMax 400 |
| `04 Tabular Modern (ISO 400-800)` | Tabular | Portra 800, T-Max, Ilford Delta |
| `05 Silver Rich B&W (ISO 400)` | Silver Rich | Tri-X 400, Ilford HP5, Neopan 400 |
| `06 Pushed High ISO (1600-3200)` | Harsh | Neopan 1600, Superia 1600, Delta 3200 |

Because the 586 film styles no longer carry `FilmGrain*` tags, you can pick a grain preset once and freely switch film styles without losing your grain.

### Optional: Fix Cool / Magenta Skin in Open Shade (`_Utilities`)
If a portrait shot in open shade (or paired with a punchy stock like `Portra 400 UC` or `Ektar 100`) leans slightly purplish-pink on skin, stack **`_Utilities ▸ 01 Skin Tone (Warm & Even)`**. It adds a dedicated `Skin Tone (Warm & Even)` Adjustment Layer that gently warms and evens out skin hues (`Hue +3.45`, `Uniformity Hue 50.5`) without affecting White Balance, skies, or foliage.

---

## Film Style Suffixes & Emulsion Codes

### Push / Pull & Matte Intensity (`- -` to `++++`)
These do **not** change Capture One's Exposure slider—they adjust RGB curves, black-point matte lift, color shift intensity, and contrast:
- **`- -` / `-`** — Subtler, cleaner film look with true dark blacks (no matte shadow lift).
- **`Base`** — Standard box-speed emulation.
- **`+` / `++` / `+++` / `++++`** — Progressively stronger pushed film look with lifted matte blacks and deeper color/contrast shifts.

### Emulsion Codes
- **Kodak Portra:** **`NC`** = Natural Color (soft, muted), **`VC`** = Vivid Color (richer contrast/saturation), **`UC`** = Ultra Color (punchiest). Plain `Portra 160` / `400` are the modern unified stocks.
- **`T`** — Tungsten-balanced film (*Portra 100T*, *Ektachrome 64T*, *Fuji T64*); gives daylight shots a cool blue cinematic cast.
- **Kodak Ektachrome:** **`G`** = neutral fine grain, **`GX`** = warm-balanced, **`VS`** = Vivid Saturation.
- **Fuji Pro:** **`160S`** = Soft (portrait), **`160C`** = Contrast (punchier).
- **`Negative`** (*FP-100c Negative*, *Polaroid 665 Negative*) — Emulates the bleached & scanned negative from peel-apart instant film rather than the paper print.
- **`Early Pull`** — Softer, lower-contrast instant film pulled apart before full development.

### Tone & Scene Modifiers
- **`HC`** — High Contrast.
- **`Warm` / `Cool` / `Cold` / `Balance Warm` / `Balance Cool`** — Shifts color balance/curves without overriding your RAW White Balance slider.
- **`Soft Highs`** — Rolls off highlights for creamier skies and bright skin tones.
- **`Contrast +` / `Contrast-Fade +`** — Added midtone punch, or punch paired with lifted matte shadows.
- **`Portrait` / `Landscape` / `Vibrant`** — Subject-tuned Color Editor adjustments.
- **`Alt` / `(2)`** — Alternate lab-scanner profile (e.g. Frontier vs. Noritsu).

---

## Key Upgrades Over the Original `Engine="900"` Pack

1. **Organized & Properly Sorted:** Grouped 586 flat styles into 73 per-stock folders with numbered short labels (`01 Base`, `02 - -`, `03 -`, `04 +`, …) to fix Capture One scrolling overflow and filename sort quirks.
2. **Skin-Tone Desaturation Bug Fixed:** Removed the accidental converter template patch (`RGB 174, 139, 97`, `Saturation -16`) present across all 586 original styles.
3. **Tamed 2013 RGB S-Curves:** Decomposed `GradationCurveRed/Green/Blue` into shared luminance contrast vs. R/G/B channel color split—preserving **100%** of each film's color cast (and matte black-point lift) while scaling the harsh 2013 Lightroom S-curve down to **25%** so shadows don't crush on Capture One's `Film Standard` curve.
4. **No Sharpening or HDR Overrides:** Stripped `UsmAmount`, `UsmRadius`, `HighlightRecovery`, and `ShadowRecovery` so native camera RAW sharpening and your dynamic-range edits stay untouched.
5. **Engine `1300`, Natural Clarity & Clean Layers (`70%` Opacity):** Upgraded to `Engine="1300"` and `ClarityMethod="3"` (*Natural*), stripped zero/neutral no-op resets and zero-shift Color Editor wedges, moved grading into self-named 100%-filled `<LDS>` Adjustment Layers starting at `70%` opacity, and added `BwEnabled="0"` to all 490 color styles so switching from a B&W stock back to a color stock never gets stuck in B&W.
6. **Modular Grain & Base Curves:** Extracted legacy `Granularity="50"` grain into 7 modular `_Film Grain` presets and added 5 camera-agnostic `_Base Curves` presets.

---

## Credits & License

- **Original Film Styles:** Based on [`lolochristen/CaptureOne_FilmStyles`](https://github.com/lolochristen/CaptureOne_FilmStyles) (MIT License).
- All modernized `Engine="1300"` layered adaptations, curve decompositions, `_Base Curves`, `_Film Grain`, and documentation in this repository are released under the **MIT License**.
