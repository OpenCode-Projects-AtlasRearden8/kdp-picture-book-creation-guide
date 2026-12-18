# Cover Design for KDP Picture Books

Your cover is your product's storefront. It is what a browser sees as a 120-pixel-wide thumbnail on Amazon. It is also what determines whether a parent clicks "Look Inside" or scrolls past. This chapter covers everything from concept through print-ready export: typography hierarchy, genre signals, thumbnail legibility, composition, and the exact KDP technical specs for a compliant cover PDF.

## Design Before Software

Do not open Canva until you answer these four questions:

1. **Who is the buyer?** (Parent buying for a child? Gift-giver? Librarian? Teacher?)
2. **What emotion should the cover evoke?** (Cozy bedtime? Adventurous discovery? Gentle humor?)
3. **What genre signals are expected?** (Picture books: bright colors, clear focal character, readable title font, simple background)
4. **What is the single focal point?** (Your main character doing something iconic from the story)

A cover without answers to these questions becomes a confusing composition that fails at thumbnail size.

## The Picture Book Cover Formula

### Layout Regions

```
┌─────────────────────────────────────────────┐
│                                             │
│   [ Title - Large, Readable, Upper Third ]  │
│                                             │
│   [ Illustration / Main Character ]         │
│   [   (Full Bleed - Extends to Edges)       │
│   [   Clear Focal Point at Center           │
│   [   Background Supports, Doesn't Compete  │
│                                             │
│   [ Author Name - Smaller, Lower Third ]    │
│                                             │
└─────────────────────────────────────────────┘
```

### Spine and Back Cover

- **Spine:** Title at top, author name at bottom, publisher logo optional at bottom center
- **Back cover:** Blurb (2–4 sentences), barcode area (bottom right, KDP auto-adds), author photo optional (bottom left)

### Blurb Template

```
[Child's name or archetype] loves [one thing]. But [problem].

[Two-sentence description of the journey/solution].

A [adjective] [adjective] story about [theme] for readers ages [range].

"[Short praise quote or testimonial]" — [Reviewer name or parent testimonial]
```

## Typography Hierarchy

| Element | Size (8.5" x 8.5" cover) | Font Recommendations | Placement |
|---------|--------------------------|----------------------|-----------|
| **Main Title** | 60–100 pt | Playfair Display, Merriweather, Montserrat Bold, Baloo 2 | Upper third, center-left |
| **Subtitle** | 24–36 pt | Montserrat, Open Sans, Lato | Below title |
| **Author Name** | 32–48 pt | Montserrat, Playfair Display | Lower third |
| **Back Cover Blurb** | 14–18 pt | Open Sans, Lato, Roboto | Left side, block |
| **Spine Title** | 18–24 pt | Montserrat Bold | Vertical center |

**Critical thumbnail test:** Zoom your cover out to 120 pixels wide. Can you still read the title? Can you identify the main character? If not, simplify: larger title, less background detail, higher contrast.

### Font Pairings That Work

| Title Font | Subtitle/Body Font | Vibe |
|------------|-------------------|------|
| Playfair Display | Montserrat | Classic, elegant, bedtime stories |
| Baloo 2 | Open Sans | Playful, energetic, ages 2–5 |
| Merriweather | Lato | Warm, literary, award-contender feel |
| Fredoka | Quicksand | Soft, rounded, gentle humor |

**Avoid:** Comic Sans, Papyrus, Curlz MT, anything handwritten-style as title font (illegible at thumbnail size), more than 2 font families total.

## Color Psychology for Covers

| Color | Emotion | Best For | Avoid Pairing With |
|-------|---------|----------|-------------------|
| Warm Yellow | Cheerful, optimistic | Morning stories, discovery | Dark brown |
| Soft Blue | Calm, trustworthy | Bedtime, gentle stories | Neon green |
| Terracotta / Peach | Warm, approachable | Family, friendship | Purple |
| Sage Green | Natural, gentle | Nature stories, quiet books | Red |
| Deep Purple | Magical, mysterious | Fantasy, bedtime stars | Orange |

**Rule:** Max 3 dominant colors on cover. Background = 1 neutral or soft color. Character = 1–2 contrasting colors. Title text = dark on light or light on dark (high contrast).

## Thumbnail Test Checklist

Export your cover at 120 x 120 pixels (Amazon's mobile thumbnail size) and verify:

- [ ] Title is readable at 120px width
- [ ] Main character silhouette is identifiable
- [ ] Background detail doesn't create visual noise
- [ ] Color contrast is strong (dark text on light bg or light text on dark bg)
- [ ] Author name is present but not competing with title

If any check fails: Simplify. Remove background detail. Increase title size. Boost contrast.

## KDP Cover Technical Specifications

### Dimensions Formula (Paperback)

For 8.5" x 8.5" trim:

| Component | Formula | Example (32 pages) |
|-----------|---------|-------------------|
| **Front cover width** | Trim width + 0.5" spine wrap (0.25" each side) | 8.5" + 0.5" = 9.0" |
| **Spine width** | Page count × spine thickness per page | ≈ 0.125" (varies by paper type) |
| **Back cover width** | Trim width + 0.5" spine wrap | 9.0" |
| **Total cover width** | Front + spine + back | 9.0" + 0.125" + 9.0" = 18.125" |
| **Cover height** | Trim height + 0.5" bleed (0.25" top + bottom) | 8.5" + 0.5" = 9.0" |
| **Bleed** | 0.125" on all 4 sides | Extend art beyond trim edges |

### Exact Cover Size for 8.5" x 8.5" Square, 32 Pages

| Dimension | Value |
|-----------|-------|
| Front panel | 9.0" × 9.0" (includes spine wrap) |
| Spine panel | 0.125" × 9.0" |
| Back panel | 9.0" × 9.0" (includes spine wrap) |
| **Total** | **18.125" × 9.0"** |
| **Bleed** | +0.125" each side → 18.375" × 9.25" |

**Important:** The exact spine width depends on your actual page count and paper type. Always use KDP's Cover Calculator after uploading your interior:

1. Upload interior PDF → KDP calculates spine width
2. Note the spine width (e.g., 0.13")
3. Update cover: Front panel + spine width + back panel
4. Re-export cover PDF
5. Upload cover PDF

### Resolution Requirements

| Element | Minimum DPI | Recommended DPI |
|---------|-------------|-----------------|
| Full cover art | 300 | 300 |
| Title/author text | Vector (no DPI limit) | Vector |
| Author photo | 300 | 600 |

Generate your cover at 300 DPI minimum: 18.375" × 9.25" at 300 DPI = 5512 × 2775 pixels.

### File Format

- **Upload format:** Single PDF containing front cover + spine + back cover as one continuous spread
- **Color space:** sRGB (NOT CMYK)
- **Bleed marks:** Include crop marks and bleed marks
- **Fonts:** Embedded (Canva auto-embeds; LaTeX requires `fontspec` + `xelatex`)

## Cover Design in Canva: Step-by-Step

### Step 1: Create Custom Size

1. Canva → "Create a design" → "Custom size"
2. **Width:** 18.125 inches (front + spine + back)
3. **Height:** 9.0 inches
4. Click "Create new design"
5. Canva adds 0.125" bleed automatically around edges

### Step 2: Divide the Canvas

Create three sections mentally or with faint ruler guides:

| Panel | X Position | Width |
|-------|------------|-------|
| Front cover (right side when viewing cover spread) | Left edge | 9.0" |
| Spine | 9.0" | 0.125" |
| Back cover | 9.125" | 9.0" |

Add ruler guides at:
- 0.25" from each outer edge (trim safety margin)
- Center of each panel (center guides)

### Step 3: Upload Illustration

Use one of your story illustrations scaled to cover the full front cover panel:
1. Upload PNG from `final/spread-01-left.png` (or create cover-specific artwork)
2. Drag to cover front panel + bleed edges
3. Scale so the main character sits center-left of front cover panel
4. **Do not place character across spine** unless you want the spine wrap to split them (avoid for beginners)

### Step 4: Add Text Elements

#### Title (Front Cover)

1. Text → "Add a heading"
2. Type your title
3. Font: Playfair Display or Baloo 2
4. Size: 80–120 pt (large enough to read at 120px thumbnail)
5. Color: Dark charcoal (#2C3E50) or white with outline on busy background
6. Position: Upper third of front cover panel, center horizontally within that panel
7. **Check:** Title does not overlap spine area

#### Author Name

1. Text → "Add a heading"
2. Type "By [Your Name]" or "[Your Name]"
3. Font: Montserrat or Playfair Display
4. Size: 36–48 pt
5. Position: Lower third of front cover panel
6. **Check:** Not touching bottom bleed edge

#### Subtitle / Tagline

1. Smaller text (24–32 pt)
2. Position: Directly below title or between title and illustration
3. Color: Secondary color from your palette

### Step 5: Spine Design

1. Create text box on spine panel
2. Rotate text vertically (Canva: select text → rotate handle → 90°)
3. Font: Montserrat Bold, 24–32 pt
4. Content: Title at top, author name below
5. **Check:** Spine width matches KDP's calculator

### Step 6: Back Cover

| Element | Position | Size |
|---------|----------|------|
| Blurb | Upper 60% of back panel | 14–18 pt, left-aligned |
| Author photo | Lower left, optional | 2×2" max, circular or square |
| Author bio | Below photo | 12–14 pt |
| Barcode area | Bottom right | Leave empty (KDP adds it) |
| Background color | Entire back panel | Solid or gradient, extend to bleed edges |

### Step 7: Export Cover PDF

1. Share → Download → PDF Print
2. **Check:** "Crop marks and bleed marks"
3. Download and verify:
   - File opens in Preview / Acrobat Reader
   - Crop marks visible around all four edges
   - Spine text readable
   - Title and author visible on front panel
   - No elements cut off at trim line

## Composition Rules for Picture Book Covers

### The Rule of Thirds

Divide front cover into a 3×3 grid. Place:
- Main character: Near one of the four intersection points
- Title: Along top horizontal third
- Author name: Along bottom horizontal third

### Focal Contrast

Your main character should contrast with background:
- Character warm colors on cool background, OR vice versa
- Character saturated on muted background, OR vice versa
- Character detailed on simple background

### Negative Space

Leave 20–30% of cover as empty background. This gives:
- Title breathing room
- Amazon UI elements (badge overlays) space without covering title
- Clean thumbnail appearance

### No Clip Art

Do not use stock clip art. Your cover must use:
- Your AI-generated illustrations (from Chapter 2)
- Your original drawings
- Commissioned art only if you own full rights

**Why:** Canva free stock elements appear on thousands of other books. Your book needs a unique visual identity.

## Genre Signal Checklist

Compare your cover against bestsellers in your sub-genre:

| Signal | What It Communicates | Your Cover |
|--------|---------------------|------------|
| Bright primary colors | Ages 2–5, playful | □ |
| Soft pastels | Bedtime, gentle, ages 3–6 | □ |
| Clear animal character | Character-driven story | □ |
| Simple title font | Readable, professional | □ |
| Illustrated background (not photo) | Picture book, not early reader | □ |

If you check fewer than 3 boxes, reconsider your design direction.

## Common Cover Mistakes

| Mistake | Result | Fix |
|---------|--------|-----|
| Title too small | Illegible at thumbnail | Increase to 60–100 pt |
| Too many fonts | Looks amateur, cluttered | Max 2 font families |
| Character lost in background | No focal point | Increase contrast, simplify background |
| Text on spine too long | Spine text wraps poorly | Shorten title for spine; author name only |
| CMYK color profile | KDP rejects or colors shift wrong | Convert to sRGB before export |
| No bleed | White borders after printing | Art must extend 0.125" beyond trim edge |
| Barcode area covered | KDP adds barcode over your art | Leave bottom right of back cover clear |

## Back Cover Blurb: Fill-in Template

```
Meet [Character Name], a [species] who [one defining trait].

When [inciting incident], [character] must [goal].

Along the way, [character] learns [theme/lesson].

A [adjective] story about [theme] for readers ages [range].

"[Praise quote]" — [Source]
```

### Example

```
Meet Milo, a mouse who loves cheese, naps, and the view from the highest kitchen shelf.

But when Milo's favorite cheese sits across the counter gap, he'll need more than mouse legs to reach it.

From failed spoons to spaghetti bridges, Milo discovers that persistence—and one good noodle—can solve any problem.

A cozy, illustrated adventure about creativity and courage for readers ages 3–7.

"Adorable!" — Reader Review
```

## Next Steps

Your cover PDF is print-ready. You now have:
1. A completed interior PDF (Chapter 3)
2. A completed cover PDF (this chapter)

Upload both to KDP via Bookshelf → "Add a new title." Order a physical proof copy before approving for sale.

Then proceed to **Chapter 5: Marketing Assets** for social media graphics, ad copy, launch emails, and promotional materials that will help your book find readers after launch.

---

*Part of the KDP Picture Book Creation Guide by Asdale Dynamics, LLC. See [README](../README.md) for full table of contents.*