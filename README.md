# Capture One Film Simulations Layered

A modernized, organized, Engine `1300` Adjustment Layer edition of the 586 LoloChristen / VSCO film styles for **Capture One 16+**, plus modular `_Base Curves`, `_Film Grain`, and `_Utilities` helpers.

Built and validated on 40MP Fujifilm X-Trans V (X-E5) and 20MP Micro Four Thirds (Olympus E-M5 Mark III) RAW files, and designed to work cleanly across any camera supported by Capture One.

---

## Sample Results

Each image is split down the middle: Capture One's default rendering on the left, a layered film style on the right. Shot in Korea on the Fujifilm X-E5 and Olympus E-M5 Mark III.

All five use the same stack: `01 Film Standard` + `Fuji ▸ Fortia SP ▸ 02 - -` (`70%`) + `01 Skin Tone (Warm & Even)` (`100%`) + `02 Soft Portrait (ISO 160-200)`.

![Garden courtyard: original vs. film style](.github/samples/korea-01.jpg)
![Shopping street: original vs. film style](.github/samples/korea-02.jpg)
![Street vendor: original vs. film style](.github/samples/korea-03.jpg)
![Mountain and park: original vs. film style](.github/samples/korea-04.jpg)
![Evening market street: original vs. film style](.github/samples/korea-05.jpg)

---

## Why This Exists

Finding reliable, consistent, free film style packs for modern Capture One is surprisingly hard. Most widely shared community packs—including the original 2016 LoloChristen conversion of Lightroom VSCO presets—were built for **Capture One 9 (`Engine="900"`)** and 16–20MP sensors. When used in Capture One 16+ today, they suffer from a handful of frustrating issues:

- **Broken scrolling & chaotic sorting:** Hundreds of styles dumped flat inside `Kodak/` (243 files) and `Fuji/` (164 files), with Capture One's filename sort pushing base styles to the very bottom.
- **Hidden destructive overrides:** Every style overwrites your camera's native RAW sharpening down to `0–40`, resets your Highlight/Shadow Recovery, resets Contrast/Clarity to `0`, and switches Clarity off Capture One's modern *Natural* method.
- **A hidden skin-tone bug:** All 586 original `.costyle` files accidentally carried an identical leftover Skin Tone Color Editor patch (`RGB 174, 139, 97`, `Saturation -16`) from the original conversion template, dulling warm skin and golden-hour tones even on landscape and B&W styles.
- **Aggressive 2013 RGB S-curves:** Heavy Lightroom-era S-curves (pulling quarter-tone shadows from `25% → 13%`) stack on top of Capture One's `Film Standard` curve and crush shadows in sunlit scenes.
- **No non-destructive layer workflow:** Styles dumped directly onto Background with no Opacity control and coarse `Granularity="50"` grain baked in.

This repository fixes those issues while keeping each style's original color split.

---

## What's Inside

```text
.
├── _Base Curves/       # 5 camera-agnostic 1-click base curves (Film Standard, Extra Shadow, Linear, Auto…)
├── _Film Grain/        # 7 modular film grain presets (00 Grain Off → 06 Pushed High ISO)
├── _Utilities/         # Stackable helper layers (01 Skin Tone Warm & Even)
├── Agfa/               # 10 film stocks (87 styles) — Vista, Ultra, Scala, RSX, Optima, Portrait XPS
├── Fuji/               # 23 film stocks (164 styles) — 400H, Velvia, Provia, Astia, Fortia SP, Superia, Neopan, FP-100c…
├── Ilford/             # 3 film stocks (12 styles) — HP5, Delta 3200, Pan F Plus 50
├── Kodak/              # 29 film stocks (243 styles) — Portra, Gold, Ektar, UltraMax, Ektachrome, Tri-X, T-Max…
├── Polaroid/           # 5 film stocks (41 styles) — 665, 669, 690, Time-Zero (Expired)
└── PX/                 # 3 film stocks (39 styles) — PX-70, PX-680, PX-100UV+
```

---

## Installation & One-Time Setup

**Easiest:** download [`Capture-One-Film-Simulations-Layered.costylepack`](https://github.com/JorgeFrias/Capture-One-Film-Simulations/releases/latest/download/Capture-One-Film-Simulations-Layered.costylepack) from the latest release and double-click it. Capture One imports every style into a **Capture One Film Simulations Layered** group.

**Or clone with git** (lets you update later with `git pull`) directly into your Capture One Custom Styles directory:

- **macOS:**
  ```bash
  cd ~/Library/Application\ Support/Capture\ One/Styles
  git clone https://github.com/JorgeFrias/Capture-One-Film-Simulations.git "Capture One Film Simulations Layered"
  ```
- **Windows:**
  ```powershell
  cd "$env:LOCALAPPDATA\CaptureOne\Styles"
  git clone https://github.com/JorgeFrias/Capture-One-Film-Simulations.git "Capture One Film Simulations Layered"
  ```

Then in Capture One:
1. **Restart Capture One** so it indexes the new folder cleanly.
2. Enable **Stack Styles** (steps under [How to Use It](#how-to-use-it-5-step-modular-workflow)).

---

## How to Use It (5-Step Modular Workflow)

> **Prerequisite — Enable `Stack Styles`:**
> 1. Open the **Styles and Presets** tool (`STYLE` tab).
> 2. Click the `...` (Action) menu in the top-right corner of the tool.
> 3. Check `Stack Styles` so a checkmark appears next to it.
>
> With `Stack Styles` enabled, you can combine `_Base Curves` + any **Layered Film Style** + `_Utilities` + `_Film Grain` without one overwriting the others. Click any active style again to remove its checkmark, or see the [Capture One Stack Styles documentation](https://support.captureone.com/hc/en-us/search?query=Stack+Styles) for more details.

### 1. Balance Your Photo on Background First
On the **Background (`Image Layer`)**, set your **Exposure**, **White Balance**, and **Highlight / Shadow Recovery**. The layered styles never touch Exposure, White Balance, Sharpening, or HDR, so your Background edits stay as you set them.

### 2. Pick a Base Curve (`_Base Curves`)
- `01 Film Standard` — Default neutral starting point (especially useful on Fujifilm cameras so third-party styles don't double-grade on top of an in-camera Film Simulation).
- `02 Film Extra Shadow` — Best for harsh midday sunlight, backlit scenes, or high-contrast street photos.
- `03 Film High Contrast` — Snappier baseline contrast.
- `04 Linear Response` — Flat maximum-dynamic-range canvas (pair with `+0.5` to `+0.8` Exposure on Background).
- `05 Auto (In-Camera Sim)` — 1-click return to your camera's default / in-camera Fujifilm Film Simulation.

> **Multi-camera safe:** `_Base Curves` presets only set `FilmCurve` and omit `ICCProfile`, so Capture One maps the curve automatically to any camera (Fujifilm, Olympus/OM System, Sony, Canon, Nikon, Leica, etc.) while keeping that camera's native ICC profile (`ProStandard` or `Generic`).

### 3. Audition by Hovering, Then Click One Film Style
Expand any film stock folder (e.g. `Kodak ▸ Portra 400 UC` or `Fuji ▸ Fortia SP`):
- **Hover** down `01 Base`, `02 - -`, `03 -`, `04 +`, `05 ++` to preview each look live without creating layers.
- **Click** once to apply. It creates a self-named Adjustment Layer (e.g. `Fuji Fortia SP (- -)`) at **`70%` Opacity** (`100%` for black and white stocks, so no colour shows through).
- *(Tip: While `Stack Styles` is ON, delete the previous film layer in **Layers & Masks** before clicking a new one if you want to swap stocks.)*

### 4. Tune Opacity & Optional Utilities (`_Utilities`)
- Adjust the film layer's **Opacity** (`70%` default, `100%` for black and white; pull down to `30–50%` for a subtle tint, or push up to `100%` for full character).
- **Portraits in open shade:** If blue skylight or a vivid stock pushes skin slightly purplish-pink, stack `_Utilities ▸ 01 Skin Tone (Warm & Even)`. It adds a dedicated Adjustment Layer (`Hue +3.45`, `Uniformity Hue 50.5`) that warms and evens skin tones without touching White Balance, skies, or foliage—so you can `Copy/Apply` it across an entire roll.

### 5. Finish with Optional Grain (`_Film Grain`)
Pick a grain preset suited to your stock and sensor resolution (click `00 Grain Off` anytime to reset):

| Preset | Grain Type | Best Paired With |
| :--- | :--- | :--- |
| `00 Grain Off` | Soft (`0`) | Instant grain reset |
| `01 Micro Slide (ISO 50-100)` | Tabular | Velvia 50, Provia 100F, Fortia SP, Ektar 100 *(also great on 20MP sensors)* |
| `02 Soft Portrait (ISO 160-200)` | Soft | Portra 160, Gold 200, Fuji 160S |
| `03 Classic 35mm (ISO 400)` | Soft | Portra 400, Fuji 400H, UltraMax 400 |
| `04 Tabular Modern (ISO 400-800)` | Tabular | Portra 400 UC, Portra 800, T-Max, Ilford Delta |
| `05 Silver Rich B&W (ISO 400)` | Silver Rich | Tri-X 400, Ilford HP5, Neopan 400 |
| `06 Pushed High ISO (1600-3200)` | Harsh | Neopan 1600, Superia 1600, Delta 3200 |

Because the 586 film styles carry no `FilmGrain*` tags, you can choose a grain preset once and freely switch film styles without losing your grain.

---

## Tested Use Cases & Starting Recipes

| Use Case | Recommended Stack | Why It Works |
| :--- | :--- | :--- |
| **Harsh Midday Street & Travel** | `02 Film Extra Shadow` + `Kodak ▸ Portra 400 UC ▸ 02 -` (`70%`) + `04 Tabular Modern` | Protects deep street shadows and bright sunlit skies, with Portra UC's punchy color. |
| **Coastal, Nature & Outdoor Portraits** | `01 Film Standard` + `Fuji ▸ Fortia SP ▸ 02 - -` (`70%`) + `01 Skin Tone (Warm & Even)` | Rich pine greens, volcanic rocks, and teal water from Fuji's rare slide stock, with clean, warm skin tones in shade. |
| **Everyday Warm Nostalgia** | `01 Film Standard` + `Kodak ▸ Gold 200 ▸ 01 Base` (or `03 -`, `10 Warm`) + `02 Soft Portrait` | Classic warm daylight character without the shadow crush of the original 2013 curve. |
| **Airy Portraits & Soft Light** | `01 Film Standard` + `Fuji ▸ 400H ▸ 01 Base` or `Kodak ▸ Portra 160 ▸ 01 Base` | Flattering, low-contrast skin tones and gentle pastel highlights. |
| **Landscapes & Golden Hour** | `01 Film Standard` + `Kodak ▸ Ektar 100` or `Fuji ▸ Velvia 50 ▸ 11 Landscape` + `01 Micro Slide` | Crisp reds, deep skies, and vivid foliage. |
| **Blue Hour / Cinematic Cool** | `01 Film Standard` + `Fuji ▸ T64` or `Kodak ▸ Portra 100T` | Tungsten-balanced cool blue mood for dusk and overcast streets. |
| **Classic Street Black & White** | `01 Film Standard` + `Kodak ▸ TRI-X 400` or `Ilford ▸ HP5` + `05 Silver Rich B&W` | Punchy photojournalism contrast (`Tri-X`) or wide-latitude street tones (`HP5`). |

### Multi-Camera Tip (e.g. Mixing 40MP APS-C + 20MP Micro Four Thirds)
- Apply the **exact same film layer** across both cameras—Capture One's native camera ICC profiles normalize both sensors beforehand.
- Match **White Balance (`Kelvin` / `Tint`)** on Background (or use Capture One's **Match Look** tool) if one brand's Auto WB leans cooler/warmer.
- On 20MP sensors (like Olympus/OM System MFT), step **one level finer** in `_Film Grain` (e.g. `01 Micro Slide` or `02 Soft Portrait`) so grain matches a 40MP camera's visual scale.

---

## What Changed vs. the Original `lolochristen/CaptureOne_FilmStyles` Repo

| Area | Original Repo (`Engine="900"`) | This Modernized Pack (`Engine="1300"`) |
| :--- | :--- | :--- |
| **Folder Structure** | 6 flat brand folders (up to 243 styles in one list; breaks scrolling) | **73** per-stock folders (`Kodak ▸ Gold 200`, `Fuji ▸ Velvia 50`, …; max 18 items per folder) |
| **Sorting & Labels** | Redundant brand prefixes; `Base` buried at the bottom, `Cool +` above `Cool` | Clean numbered short labels (`01 Base`, `02 - -`, `03 -`, `04 +`, …) synced across filenames and XML `Name` tags |
| **Layer Architecture** | Applied directly to Background (no Opacity slider, overwrites base edits) | Self-named 100%-filled **`<LDS>` Adjustment Layers** (e.g. `Kodak Portra 400 UC (-)`) starting at **`70%` Opacity** (`100%` for black and white) |
| **2013 RGB S-Curves** | Harsh quarter-tone shadow crush (`25% → 13%`) on 130+ styles | Decomposed `R/G/B` curves: **100%** of each film's color split and matte endpoints preserved; interior S-curve contrast tamed to **25%** |
| **Skin-Tone Bug** | Hardcoded `-16` saturation Skin Tone patch in all 586 files | Removed from all 586 files |
| **Sharpening & HDR** | Overwrote `UsmAmount` (`0–40`), `UsmRadius`, `HighlightRecovery`, `ShadowRecovery` | Removed; native camera RAW sharpening and your HDR edits stay untouched |
| **Zero-Value Resets** | Reset `Contrast="0"`, `Clarity="0"`, legacy `ClarityMethod="2"`, neutral `1;1;1` Color Balance, `1:1` curves, and 108 zero-shift HSL wedges | All no-op resets stripped; active Clarity upgraded to **`ClarityMethod="3"` (*Natural*)** |
| **B&W → Color Switching** | Switching from a B&W style to a Color style left photos stuck in B&W | All 490 color styles explicitly set `BwEnabled="0"` for automatic color restore |
| **Film Grain** | Legacy `Granularity="50"` baked into 534 styles | Extracted into **7 modular `_Film Grain` presets** (including `00 Grain Off`) tuned for high-res sensors |
| **Modular Helpers** | None | Added camera-agnostic `_Base Curves` (5 curves) and `_Utilities` (`01 Skin Tone (Warm & Even)`) |

---

## Film Style Suffixes & Emulsion Codes

### Push / Pull & Matte Intensity (`- -` to `++++`)
These do **not** move Capture One's Exposure slider—they adjust curve contrast, black-point matte lift, and color shift intensity:
- `- -` / `-` — Subtler, cleaner look with true dark blacks (no matte shadow lift).
- `Base` — Standard box-speed emulation.
- `+` / `++` / `+++` / `++++` — Progressively stronger pushed film look with lifted matte shadows and deeper color/contrast shifts.

### Emulsion Codes
- **Kodak Portra:** `NC` = Natural Color (soft, muted), `VC` = Vivid Color (richer contrast/saturation), `UC` = Ultra Color (punchiest). Plain `Portra 160` / `400` are the modern unified stocks.
- `T` — Tungsten-balanced film (*Portra 100T*, *Ektachrome 64T*, *Fuji T64*); gives daylight shots a cool blue cinematic cast.
- **Kodak Ektachrome:** `G` = neutral fine grain, `GX` = warm-balanced, `VS` = Vivid Saturation.
- **Fuji Pro:** `160S` = Soft (portrait), `160C` = Contrast (punchier).
- `Negative` (*FP-100c Negative*, *Polaroid 665 Negative*) — Emulates the bleached & scanned negative from peel-apart instant film rather than the paper print.
- `Early Pull` — Softer, lower-contrast instant film pulled apart before full development.

### Tone & Scene Modifiers
- `HC` — High Contrast.
- `Warm` / `Cool` / `Cold` / `Balance Warm` / `Balance Cool` — Shifts color balance/curves without overriding your RAW White Balance slider.
- `Soft Highs` — Rolls off highlights for creamier skies and bright skin tones.
- `Contrast +` / `Contrast-Fade +` — Added midtone punch, or punch paired with lifted matte shadows.
- `Portrait` / `Landscape` / `Vibrant` — Subject-tuned Color Editor adjustments.
- `Alt` / `(2)` — Alternate lab-scanner profile (e.g. Frontier vs. Noritsu).

---

## Releasing

Every release note is **one plain paragraph** of two to four sentences, written for photographers: what changed in the styles and why it matters, not which files or pull requests moved. No headings, lists, links or Markdown. The [website](https://jorgefrias.github.io/Capture-One-Film-Simulations-Web/) shows it as-is in its releases table.

The note is the message of an annotated tag. Pushing the tag builds the `.costylepack` and publishes the release; the workflow refuses lightweight tags and messages with more than one paragraph.

```bash
git tag -a v1.1.0 -m "Black and white styles now open at 100% opacity, so a single click gives the full look without raising the layer by hand."
git push origin v1.1.0
```

---

## Credits & License

- **Original Film Styles:** Based on [`lolochristen/CaptureOne_FilmStyles`](https://github.com/lolochristen/CaptureOne_FilmStyles) (MIT License).
- All modernized `Engine="1300"` layered adaptations, RGB curve decompositions, `_Base Curves`, `_Film Grain`, `_Utilities`, and documentation in this repository are released under the **MIT License**.
