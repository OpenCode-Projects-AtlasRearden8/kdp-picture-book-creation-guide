# KDP Formatting Specs for Picture Books

You have your storyboards planned and your illustrations generated. Now you need to turn these into a print-ready PDF that Amazon KDP will accept without rejection. This chapter covers the exact specifications KDP requires, the tools you can use, and the exact steps to get your book from folder to upload.

## KDP's Non-Negotiable Requirements

| Requirement | Value / Specification | Why It Matters |
|-------------|----------------------|----------------|
| **Trim Size** | 8.5" x 8.5" (square) recommended for beginners | Determines page count, cover dimensions, cost |
| **Bleed** | 0.125" (1/8 inch) on all sides, outside only | Prevents white borders; art must extend 0.125" beyond trim edge |
| **Margin/Gutter** | Minimum 0.25" inside, 0.5" recommended for center spread | Prevents text/images from disappearing in binding |
| **Page Count** | Minimum 24 pages, must be multiple of 4 | KDP signature folding requirement |
| **Color Profile** | sRGB only | KDP rejects Adobe RGB, CMYK; converts internally if needed |
| **Resolution** | 300 DPI minimum for color interior | Below 300 = blurry print; above 300 wastes space without visible gain |
| **File Format** | PDF (PDF 1.7 or earlier) | Single-file upload; PDF/X-1a recommended |
| **Cover File** | Separate PDF, front + spine + back | Spine width = (page count × trim thickness) + 0.25" bleed |
| **Fonts** | Embedded or subsetted | Missing fonts = substitution, layout break |

## Tools for Creating the Interior PDF

You have three options, ranked by recommendation:

### 1. Canva (Free, Easiest for Beginners)

- **Browser-based**, no install. Free tier is sufficient for picture books.
- Export → PDF Print → check "Crop marks and bleed marks"
- **KDP-specific setup:** Set trim size to 8.5" x 8.5", enable bleed, set page dimensions to 8.625" x 8.625" (trim + 0.125" bleed each side)
- **Pros:** Visual drag-and-drop, auto-align, no LaTeX learning curve
- **Cons:** Export can sometimes strip bleed marks; verify final PDF

### 2. Affinity Publisher 2 (One-time $70, Professional)

- One-time purchase, no subscription. Runs locally. Excellent KDP workflow.
- Native 300 DPI, ICC color management, precise margin guides
- **KDP-specific setup:** Document > New Document > Page size 8.5" x 8.5" (interior) / 8.625" x 8.625" (with bleed) > 32 pages > 300 DPI > sRGB > Add Master Pages > Place images → Guides for gutter > Export > PDF for Print
- **Pros:** Full control, handles multipage documents, professional results
- **Cons:** $70 upfront (but one-time)

### 3. LaTeX / Templates (Free, Power User)

- Use KDP's own templates or Overleaf with picture book templates
- Requires compiling with `xelatex` or `lualatex` for font embedding
- **Pros:** Absolute precision, version-controlled, no GUI surprises
- **Cons:** Steep learning curve; positioning images across gutter requires manual markup

**For this guide: Canva is the recommended starting point.** It handles bleed, margin, and export in one click with visual feedback.

## Step-by-Step: Building the Interior in Canva

### Step 1: Create the Canva Design

1. Go to [canva.com](https://canva.com) and sign in (free account)
2. Click "Create a design" → "Custom size"
3. **Width:** 8.625 inches
4. **Height:** 8.625 inches
5. Click "Create new design"
6. **Enable bleed:** Canva auto-adds 0.125" bleed on all sides when you set 8.625"
   - The outer canvas = 8.625" total (8.5" trim + 0.125" bleed each side)
   - Art that touches the edge of the 8.5" inner area will bleed to the edge after trimming

### Step 2: Set Up Page Masters

Canva auto-places 1 page. You need 32 (or your chosen page count).

1. Click "File" → "Make a copy" → name your project
2. Click the first page → duplicate (⌘/Ctrl + D) until you have 32 pages
3. For each spread pair (pages 4–5, 6–7, etc.), manually mark which is left/right
4. **Set gutter guides:** 
   - Add a ruler guide at 0.25" from left edge on even-numbered pages (left-hand spreads)
   - Add a ruler guide at 0.25" from right edge on odd-numbered pages (right-hand spreads)
   - Or: Add 0.5" margin guides on both sides; keep all critical content inside this safe zone

### Step 3: Place Your Illustrations

Each illustration = two facing pages (one left, one right). You have two workflows:

#### Workflow A: Full Spread → Split (Simpler)

1. Place your full-spread PNG (5120 x 2560 or similar) into a Canva page
2. The image will auto-fit to the 8.625" x 8.625" canvas
3. **Crop:** Drag the image so the center gutter area (middle 0.5") is visible on *both* left and right pages
4. **Text overlay:** Add your text directly in Canva (or import a text-free version and add later)

#### Workflow B: Left and Right Separate (More Control)

1. Split your full-spread PNG into left and right halves before Canva:
   - Full spread at 17.25" width: left = 0"–8.625", right = 8.625"–17.25"
   - Or generate two separate prompts: `left page ...` and `right page ...`
2. Place left half on left page, right half on right page
3. **Gutter safety:** Keep all important elements ≥ 0.5" from center

**Critical gutter rule:** Faces, key actions, text bubbles—anything the reader shouldn't lose—must be at least **150 pixels from the center vertical line** (for 8.5" x 8.5" at 300 DPI).

### Step 4: Add Your Text

Canva's text tools work well for picture book interiors:

1. Click "Text" → "Add a heading" or "Add a subheading"
2. Type your story text (0–50 words per spread)
3. Format: Choose a legible serif or sans-serif font
   - **Recommended:** Playfair Display (serif, classic), Montserrat (sans, modern)
   - **Avoid:** Decorative scripts, thin strokes that vanish at small sizes
4. **Position:** Place text in the upper 60% of each spread, leaving the lower 40% for illustration
5. **Font size:** 24–36 pt minimum; increase if you have fewer words per spread
6. **Line spacing:** 1.2–1.5 for readability

### Step 5: Export as Print PDF

1. Click "Share" → "Download"
2. **File type:** PDF Print
3. **Check:** "Crop marks and bleed marks"
   - This adds the crop marks and bleed area KDP expects
4. Click "Download"
5. **Verify:** Open the downloaded PDF in Preview (Mac) or Adobe Acrobat Reader
   - Crop marks should show 8.5" x 8.5" inner rectangle
   - Bleed should extend 0.125" beyond crop marks on all sides
   - No warnings or error symbols

**Do NOT export as PDF Standard or PDF/X-1a unless you know what you're doing.** Canva's PDF Print preset is KDP-compatible.

### Step 6: Verify Page Count

Open the PDF and count every page including:
- Blank pages (half title, copyright, dedication)
- Text pages
- Illustration spreads
- Back matter (author bio, etc.)
- Inside back cover

**Must be a multiple of 4.** If you have 27 pages, add 1 blank page. If you have 33, remove 1 page.

## Step-by-Step: Building the Cover in Canva

### Cover Dimensions Formula

For KDP paperback with 8.5" x 8.5" trim:

| Component | Width | Height |
|-----------|-------|--------|
| **Front cover** | 8.5" + 0.5" (0.25" each side for spine wrap) | 11" (8.5" + 0.5" top/bottom) |
| **Spine** | Spine width = (page count × spine thickness) + 0.25" | 11" (same as front/back) |
| **Back cover** | 8.5" + 0.5" (0.25" each side for spine wrap) | 11" |

**Spine thickness calculation:**
```
Spine thickness (inches) = (page count × trim thickness in inches) / 1000
```
For 8.5" x 8.5" paperback on 80# gloss paper:
- Typical thickness ≈ 0.0025" per page (0.6 mm)
- Example: 32 pages × 0.0025" = 0.08" spine
- But KDP's calculator varies by paper type; use their online calculator

**For 32 pages on standard cream paper:**
- Spine width ≈ 0.125" (KDP's calculator typically gives 0.12–0.13" for 32-page square book)
- **Cover template:** 8.5" + 0.125" + 8.5" = 17.125" wide × 11" tall

### Step 1: Create Cover Design in Canva

1. Create custom size: **17.125" width × 11" height**
   - (Or: 17.0" if using KDP's exact template; 17.25" if including extra bleed)
2. Enable bleed marks (Canva auto-adds 0.125" on all sides when you set custom dimensions)
3. Divide the canvas mentally:
   - Left panel: 8.625" = front cover + spine start
   - Middle: spine width (variable, ≈ 0.125" for 32 pages)
   - Right panel: 8.625" = back cover + spine end
4. **Upload your front illustration** (the full-spread illustration spanning pages 1–2 of your interior, or a new cover-specific artwork)
5. **Upload your title and author name** as text elements
6. **Add any subtitle, tagline, or praise quotes**

### Step 2: Cover Design Best Practices

| Element | Placement | Safety Rules |
|---------|-----------|--------------|
| **Main illustration** | Full front cover, extending to bleed edges | Keep important elements ≥ 0.25" inside trim edge (no closer than crop mark) |
| **Title** | Upper third of front cover | Keep ≥ 0.5" below top edge; ≥ 0.25" above bottom edge of title area |
| **Author name** | Lower third of front cover | Keep ≥ 0.25" above spine; ≥ 0.25" below footer area |
| **Subtitle/tagline** | Center or below title | Avoid center gutter area if possible |
| **Color/art background** | Full bleed | Must extend 0.125" beyond all trim edges; otherwise white borders appear |

### Step 3: Export Cover PDF

1. Click "Share" → "Download"
2. **File type:** PDF Print
3. **Check:** "Crop marks and bleed marks"
4. **Download** and verify:
   - Front cover: 8.5" visible area + 0.125" each side bleed + spine section
   - Spine: Correct width for your page count (use KDP's Cover Calculator to confirm)
   - Back cover: 8.5" visible area + 0.125" each side bleed
   - All text and key art ≥ 0.25" inside trim edges

### Step 4: Use KDP's Cover Calculator

After uploading your interior PDF, go to KDP's Cover Calculator:
1. Sign in to KDP → Bookshelf → "Add a new title"
2. Enter your interior specs (trim size 8.5" x 8.5", 32 pages, color interior)
3. KDP will calculate the **exact spine width**
4. Compare with your cover PDF
   - If spine on cover is too narrow: text gets cut off; KDP may reject or auto-adjust (risky)
   - If spine is too wide: white space appears on spine; interior may need adjustment

**Pro tip:** When you upload the interior PDF first, KDP shows the exact spine width. Then open your cover PDF in Preview and measure the spine area against KDP's number. Adjust in Canva if needed (add or remove space), re-export, and re-upload.

## Common Formatting Mistakes and Fixes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| **Bleed not included** | White borders on all pages after printing | Re-export with "Crop marks and bleed marks" checked; ensure art touches outer edge of Canva canvas |
| **Text in gutter** | Text disappears in binding | Move all text ≥ 0.25" from center vertical line; generate spreads left/right separate |
| **Color profile wrong** | Colors look dull/muted after print | Convert all files to sRGB before importing; KDP does NOT convert Adobe RGB → sRGB well |
| **Page count not multiple of 4** | Upload error, blank pages added | Count pages; add blank page at end or remove a page |
| **Spine text too narrow** | Title cuts off; KDP auto-adjusts (often poorly) | Use KDP Cover Calculator; redesign cover with correct spine width |
| **Resolution too low** | Pixelated/blurry print | Verify 300 DPI at trim size; upscale with Real-ESRGAN before placing |
| **Font not embedded** | Weird substitution font on KDP preview | In Canva, fonts are auto-embedded in PDF Print export. If using LaTeX, use `fontspec` and `XeLaTeX` |

## Batch Assembly Script (Optional)

If you're comfortable with Python, this script checks all your final illustrations and generates a Canva-ready structure:

```python
#!/usr/bin/env python3
import json
from pathlib import Path

try:
    from PIL import Image
except ImportError:
    Image = None  # PIL not installed; resolution check skipped with note

PROJECT = Path(".")
ILLUST_DIR = PROJECT / "final"  # Your PNGs: spread-01-left.png, spread-01-right.png, etc.
CANVA_LAYOUT = PROJECT / "canva_layout.json"

MIN_DPI = 300
TRIM_INCHES = 8.5

# Compute minimum pixel dimension at 300 DPI for trim size
MIN_PIXELS = int(TRIM_INCHES * MIN_DPI)

# Check all illustrations meet KDP specs
for png in sorted(ILLUST_DIR.rglob("*.png")):
    size_kb = png.stat().st_size / 1024
    if Image:
        try:
            with Image.open(png) as img:
                pixels = max(img.size)  # wider or taller dimension
                meets_res = pixels >= MIN_PIXELS
                print(f"{png.name}: {size_kb:.0f} KB — {pixels} px — 300 DPI minimum: {'PASS' if meets_res else 'FAIL'}")
        except Exception as e:
            print(f"{png.name}: {size_kb:.0f} KB — read error: {e}")
    else:
        print(f"{png.name}: {size_kb:.0f} KB — PIL not installed; resolution verification skipped (install `pip install Pillow` to enable)")

# Generate Canva page mapping
layout = {
    "trim_size": "8.5 x 8.5",
    "page_count": 32,
    "bleed": 0.125,
    "spreads": []
}

for spread_num in range(1, 13):  # 12 spreads = 24 pages + covers
    left = f"spread-{spread_num:02d}-left.png"
    right = f"spread-{spread_num:02d}-right.png"
    layout["spreads"].append({
        "spread": spread_num,
        "left_file": left if (ILLUST_DIR / left).exists() else None,
        "right_file": right if (ILLUST_DIR / right).exists() else None,
        "gutter_safe": True  # Will be True if your prompts respected 0.5" margin
    })

CANVA_LAYOUT.write_text(json.dumps(layout, indent=2))
print(f"Layout map written to {CANVA_LAYOUT}")
```

Run: `python verify_and_assemble.py`

This doesn't create the PDF but verifies your assets are present and generates a mapping you can follow in Canva.

## Next Steps

Your illustrations are PDF-ready, your interior layout plan is ready, and your cover dimensions are calculated. Proceed to **Chapter 4: Cover Design** for a deeper dive on designing a cover that sells, including typography hierarchy, genre signals, and thumbnail testing.

Or, if your assets are ready, move directly to **Chapter 5: Marketing Assets** to create the social media graphics, ad copy, and launch materials that will help your book find readers.

---

*Part of the KDP Picture Book Creation Guide by Asdale Dynamics, LLC. See [README](../README.md) for full table of contents.*