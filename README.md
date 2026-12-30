# Sliding Window Cutting & Glass Measurement Calculator

A browser-based tool built for **Anil Patil's Sliding Window Workshop** (Shirawali, Alibag) on **December 28, 2026** to convert 4 outer wall measurements into exact internal shutter and glass cutting sizes (in inches) for 1-track, 2-track, 3-track, and 4-track windows.


## The Problem
At the workshop, fabricating a sliding window starts with measuring all 4 outer sides of the wall opening (`Top`, `Bottom`, `Left`, `Right`). Calculating the inner shutter pipes (top, bottom with bearing wheel, handle, interlock) and glass cutting sizes by hand on a phone calculator for every order takes extra time and risks costly cutting errors—especially when walls are not perfectly square.

## Workshop Formulas Used (Inches)
Based on the workshop's handwritten deduction chart for `18x40` and `18x50` aluminium sections:
- **Usable Outer Size:** `min(top_w, bottom_w)` and `min(left_h, right_h)` (prevents shutters from jamming on uneven walls)
- **Shutter Width (Top & Bearing Bottom):** `(Usable Width - Track Deduction) ÷ Track Count`
  - **1-Track:** `-4.5"` | **2-Track:** `-6.5"` | **3-Track:** `-8.0"` | **4-Track:** `-9.5"`
- **Shutter Height (Handle & Interlock):** `Usable Height - 1.5"` (accounts for frame + bottom bearing wheel clearance)
- **Glass Width:** `Shutter Width + 5/8"` (`+0.625"`)
- **Glass Height:** `Shutter Height - 3.0"`

*(All deduction constants can be tweaked live inside the **Live Deduction Settings** panel in `index.html`.)*

## How to Run
1. Open `index.html` directly in any browser (or right-click → **Open with Live Server** in VS Code).
2. Enter the 4 outer measurements (`Top W`, `Bottom W`, `Left H`, `Right H`), select the aluminium series (`18x40` or `18x50`) and track type (`1` to `4`), and view the cutting sizes (both decimal and 1/8" fractions) along with the live SVG schematic.
3. Click **Upload data.csv** to process a batch of orders. Any invalid or missing rows are safely skipped and flagged in red instead of crashing.
4. Click **Export Results CSV** to download the calculated cutting sheet.

## Real Output Sample (from `data.csv`)
**[Paste 2–3 real calculated rows here after uploading your `data.csv`]**

## What It Gets Wrong / Limitations
- **Mosquito mesh shutters:** The workshop also builds separate mosquito-mesh shutters, which are not differentiated automatically from glass shutters in the current width/height formula.
- **Equal shutter widths:** Assumes equal shutter divisions for 3-track and 4-track windows; custom overlap rules or unequal center-meeting shutters must be calculated manually.
- **Heavy-duty bearing wheels:** Uses a default `-1.5"` height clearance for standard bottom bearing wheels; if a larger or double-bearing wheel is used, the clearance must be updated manually in the Live Deduction Settings panel.
- **Severely out-of-square walls:** Warns when `|top - bottom| > 0.5"` or `|left - right| > 0.5"` and uses the smaller side, but does not calculate packing or shim thickness needed during installation.

## Repository Structure
- `index.html` — Main calculator web app with SVG preview, live deduction settings, and CSV batch processor
- `research.md` — Problem statement, existing solutions comparison, and sources read
- `fieldwork.md` — Workshop visit notes, interview with Anil Patil, and photo descriptions
- `data.csv` — 20+ real window order measurements collected at the workshop
- `photos/` — Timestamped photos from the workshop visit (Dec 30, 2026)
- `reflection.md` — Personal reflection written without AI
- `ai-chats/` — Exported AI conversations used while building the project
```[cite: 1, 2, 3, 4, 5, 6]