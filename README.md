# TypeFit: Human Factors Type Generator

`Type-Size-It.html` is the standalone V1.5 HTML version of TypeFit.

**Live web app:** [https://shayxie-com.pages.dev/typefit](https://shayxie-com.pages.dev/typefit)

TypeFit calculates AAMI/ANSI HE75 compliant critical and non-critical text sizes for embedded screens in seconds, instead of 2–5 workdays. Designers use it when a new display size, resolution, or viewing distance would otherwise require a fresh human factors check.

It is built for people designing:

- Medical devices and Software as a Medical Device (SaMD)
- Smartwatches
- Car dashboards
- Home hubs
- Kiosks
- TVs
- Gaming consoles
- Printers with touch interfaces

## Figma Plugin (V2.0)

**TypeFit | Guidance for Touchscreens** is the V2.0 Figma plugin, published on March 16, 2026:

[https://www.figma.com/community/plugin/1615468566038415849](https://www.figma.com/community/plugin/1615468566038415849)

The plugin auto-generates native Figma artboards and type scales from the same HE75 viewing-distance rules. It keeps the calculation inside the design file, so teams can produce screen-sized frames, type styles, and touch-target references without leaving Figma.

## Live web app

Open the full standalone HTML app here:

**[https://shayxie-com.pages.dev/typefit](https://shayxie-com.pages.dev/typefit)**

That hosted page is the same V1.5 calculator as `Type-Size-It.html`. Enter a screen size, choose viewing-distance units, and read the critical and non-critical type sizes in the browser.

## Case study

Read the TypeFit case study here:

[https://shayxie-com.pages.dev/work/type-size-it-text-size-generator](https://shayxie-com.pages.dev/work/type-size-it-text-size-generator)

The case study covers the original problem, the V1.5 HTML release on November 4, 2025, and the V2.0 Figma plugin release on March 16, 2026.

## How it works

`Type-Size-It.html` is a single-file calculator. Enter the screen, choose how conservative the type sizes should be, and the page returns pixel sizes plus physical character heights for six common viewing distances.

### Inputs

**Screen Info**

| Input | Default | Notes |
| --- | --- | --- |
| Width | `1280` px | Screen width in pixels |
| Height | `800` px | Screen height in pixels |
| Diagonal | `12.1` | Screen diagonal, with an `in` / `cm` toggle |

**Text Sizing**

| Control | Options | Default |
| --- | --- | --- |
| Viewing Distance | `Units: in and ft`, `Units: cm and m` | Imperial (`in` and `ft`) |
| Critical Information | Upper Preferred, Minimal, Range | Upper Preferred |
| Non-critical Information | Upper Preferred, Minimal, Range | Minimal |

The six viewing distances, with the context labels shown in the tool, are:

| Imperial | Metric | Context shown in the tool |
| --- | --- | --- |
| 16 in | 41 cm | e.g., phone |
| 2 ft | 61 cm | e.g., laptop |
| 3 ft | 91 cm | e.g., across the bed (short side) |
| 6 ft | 183 cm | e.g., across the bed |
| 8 ft | 244 cm | e.g., across the bed |
| 10 ft | 305 cm | e.g., across the room |

### Calculations

**Pixels per inch**

```text
diagonal_px = √(width² + height²)
diagonal_in = diagonal, or diagonal / 2.54 when the diagonal is entered in cm
PPI         = diagonal_px / diagonal_in
```

The Screen Info card shows PPI rounded to the nearest integer. Font-size math uses the unrounded PPI.

**Aspect ratio**

Width and height are reduced by their greatest common divisor. The default `1280 × 800` screen displays as `8:5`.

**Visual-angle bounds used by the tool**

| Task | Minimal | Upper Preferred |
| --- | --- | --- |
| Critical information | 0.2667° | 0.3667° (22 minutes of arc) |
| Non-critical information | 0.2° (12 minutes of arc) | 0.233° |

**Character height**

For the six built-in distances, Upper Preferred critical heights and Minimal non-critical heights come from the HE75 reference table stored in the tool:

| Distance | Critical character height | Non-critical character height |
| --- | --- | --- |
| 16 in | 0.102 in | 0.056 in |
| 2 ft (24 in) | 0.154 in | 0.084 in |
| 3 ft (36 in) | 0.230 in | 0.126 in |
| 6 ft (72 in) | 0.462 in | 0.252 in |
| 8 ft (96 in) | 0.616 in | 0.336 in |
| 10 ft (120 in) | 0.768 in | 0.420 in |

The other two bounds are calculated from viewing distance:

```text
critical minimal height     = distance_in × tan(0.2667°)
non-critical upper height   = distance_in × tan(0.233°)
```

If a distance were ever outside that table, the tool would fall back to:

```text
character height = 2 × distance × tan(visual angle / 2)
```

**Font size**

```text
font size (px) = round(character height in inches × PPI)
```

The generator treats font size as approximately equal to capital-letter height, matching HE75 character-height guidance and Figma’s pixel font sizes.

**Range mode**

Range mode reports the Minimal and Upper Preferred sizes together, for example `42–58 px`, with the matching character-height span underneath.

### Outputs

The page updates live and shows:

- Aspect ratio
- PPI
- A results table with viewing distance, critical information size, and non-critical information size
- Pixel font size as the primary value
- Character height in inches as the secondary value

With the default screen (`1280 × 800` px, `12.1` in diagonal, about 125 PPI), Upper Preferred critical sizes, and Minimal non-critical sizes, the table reads:

| Viewing distance | Critical information | Non-critical information |
| --- | --- | --- |
| 16 in | 13 px (0.102") | 7 px (0.056") |
| 2 ft | 19 px (0.154") | 10 px (0.084") |
| 3 ft | 29 px (0.230") | 16 px (0.126") |
| 6 ft | 58 px (0.462") | 31 px (0.252") |
| 8 ft | 77 px (0.616") | 42 px (0.336") |
| 10 ft | 96 px (0.768") | 52 px (0.420") |

**Export**

The Export menu offers three outputs:

1. **Figma Plugin (coming soon)** copies a Figma plugin script that builds a type-sizing reference frame. The published V2.0 plugin is the current in-Figma workflow.
2. **SVG File** downloads an artboard at the entered screen size. It draws critical and non-critical samples at the calculated pixel sizes, and it annotates HE75 touch targets: a minimum touch target of 0.6" (15.24 mm) and a minimum center-to-center spacing of 0.8" (20.32 mm), converted with the screen PPI.
3. **Quick Reference** downloads a PNG summary of the current screen inputs and results table.

### Traceable HE75 references

The About HE75 Standard card cites the source guidance used by the calculator:

- Table 6.2, “Recommended character height and corresponding font sizes for various reading distances”
- Section 3.21, “Character Height: Distance between the top and bottom of edges of a non-accented capital letter” [ISO 9241-3:1992]
- Critical tasks use a 0.2667°–0.3667° visual-angle range
- Non-critical tasks use a 0.2°–0.233° visual-angle range
- Figma uses px for font sizes, which this generator provides directly

## Quick start

### Use the live web app

Open [https://shayxie-com.pages.dev/typefit](https://shayxie-com.pages.dev/typefit) in any modern browser. No download is required.

### Install the Figma plugin

1. Open [TypeFit | Guidance for Touchscreens](https://www.figma.com/community/plugin/1615468566038415849) on Figma Community.
2. Install the plugin.
3. In a Figma file, run **TypeFit | Guidance for Touchscreens** to auto-generate native artboards and type scales.

### Download and open the HTML tool

1. Download [`Type-Size-It.html`](./Type-Size-It.html) from this repository.
2. Open the file in any modern browser.
3. Enter the screen width, height, and diagonal, then read the critical and non-critical sizes.

The HTML version has zero dependencies. It runs locally, with no install step, server, or network connection.

If GitHub Pages is enabled for this repository, `index.html` redirects to `Type-Size-It.html`, so the hosted root URL opens the calculator.

## License

This project is released under the [MIT License](./LICENSE). Copyright Shay Xie.
