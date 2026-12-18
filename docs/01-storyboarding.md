# Storyboarding Your Picture Book

Storyboarding is the single most important step before you generate a single image. A picture book is not a text book with illustrations added—it is a marriage of words and pictures where each carries half the narrative weight. KDP's print-on-demand process requires you to know your final page count, trim size, and layout *before* you create images. This chapter walks you through planning every spread so your AI image generation produces exactly what you need, the first time.

## Choose Your Trim Size and Page Count First

KDP offers these standard trim sizes for picture books:

| Trim Size (inches) | Best For | Notes |
|-------------------|----------|-------|
| 8.5" x 8.5" | Square format, modern feel | Popular for children's books; good for full-bleed art |
| 8.5" x 11" | Landscape or portrait | Standard letter size; slightly cheaper to print |
| 11" x 8.5" | Landscape orientation | Ideal for wide panoramic spreads |
| 8" x 10" | Traditional portrait | Classic picture book proportion |

**Recommendation for beginners:** 8.5" x 8.5" square. It handles both portrait and landscape art well, looks professional, and KDP's cover calculator is straightforward for square books.

### Page Count Rules

- KDP paperback minimum: 24 pages
- Picture books typically: 24, 32, or 40 pages
- Page count must be a multiple of 4 (for print signatures)
- Page 1 is always a right-hand page (recto)
- Page 2 is the back of page 1 (verso)

**Standard 32-page structure:**

| Pages | Content |
|-------|---------|
| 1 | Half title (optional) or blank |
| 2 | Copyright / dedication |
| 3 | Title page |
| 4–5 | First spread (story begins) |
| 6–29 | Story spreads (12 spreads = 24 pages) |
| 30–31 | Final spread + author bio / back matter |
| 32 | Back cover (blank inside) |

**Your working page budget:** 12–14 story spreads. Each spread = two facing pages that work together as one visual unit.

## The Spread-by-Spread Planning Template

Create a simple spreadsheet or table with these columns:

| Spread | Page Numbers | Text (Rough) | Visual Description | AI Prompt Notes |
|--------|--------------|--------------|-------------------|-----------------|
| 1 | 4–5 | "Once there was a..." | Wide landscape, morning light, small character enters from left | Character design ref, color palette, mood |
| 2 | 6–7 | "But then..." | Close-up of character's face, surprise expression | Consistent character, emotional beat |
| ... | ... | ... | ... | ... |

**Fill in every row before generating images.** This prevents the most common beginner mistake: generating beautiful but unusable images that don't match your text, don't fit the trim size, or break character consistency.

## Writing Text for the Visual Medium

Picture book text is spare—typically 0–50 words per spread. The pictures do the heavy lifting. When drafting:

1. **Write for the page turn.** Each spread should end with a mini-cliffhanger or question that the next spread answers visually.
2. **Leave room for the art.** If the text says "The cat sat on the mat," the art shows *which* cat, *which* mat, the lighting, the mood. Don't describe what the art will show.
3. **Count your spreads.** Aim for 12–14 story spreads. If you have 20, cut. If you have 8, expand.
4. **Paginate in your head.** Read the dummy aloud, turning imaginary pages. Does the rhythm work?

### Example: 32-Page Picture Book Text Map

| Spread | Pages | Text (Final Polish) | Visual Beat |
|--------|-------|---------------------|-------------|
| 1 | 4–5 | "Milo the mouse loved three things: cheese, naps, and the view from the highest shelf." | Wide kitchen view, morning sun, tiny Milo on top shelf |
| 2 | 6–7 | "But the highest shelf had a problem." | Close-up: Milo peering over edge, seeing the counter gap |
| 3 | 8–9 | "A canyon. A chasm. A jump too far for mouse legs." | Dramatic low angle, the gap looks enormous |
| 4 | 10–11 | "Milo tried a spoon. *Clatter.* Too short." | Action beat: spoon bridge fails, Milo safe but frustrated |
| 5 | 12–13 | "A whisk? *Wobble.* Too bendy." | Whisker bridge bends comically |
| 6 | 14–15 | "A pasta ladle? *Slip.* Too slippery." | Ladle slides, Milo grabs rim |
| 7 | 16–17 | "Then Milo spotted the spaghetti." | Discovery moment: spaghetti strand spans the gap |
| 8 | 18–19 | "One noodle. Two paws. One careful step." | Tension: Milo crossing the spaghetti tightrope |
| 9 | 20–21 | "Wobble. Wiggle. *Whoosh*—he made it!" | Triumph: Milo on the counter, cheese in sight |
| 10 | 22–23 | "The cheese was glorious. But the view..." | Milo eating, looking out window |
| 11 | 24–25 | "...was better shared." | Milo lowering spaghetti for a friend |
| 12 | 26–27 | "Now two mice nap on the highest shelf." | Cozy wide shot, two mice, afternoon light |
| 13 | 28–29 | "And the cheese? Always within reach." | Final beat: spaghetti bridge permanent, cheese wedge |
| 14 | 30–31 | "The End. (Ask Milo for a tour.)" | Back matter: author bio, Milo sketch, QR to website |

Notice: every spread has a clear visual beat. The AI prompt for each will reference the same character (Milo), same setting (kitchen), evolving time of day, and consistent style.

## Building Your Character Bible

Before you generate a single illustration, define your main character(s) in a reference document. This is your **consistency anchor** for every AI prompt.

### Character Bible Template

```
Character Name: Milo
Species: Mouse
Age/Size: Adult mouse, fits in a teaspoon
Color Palette:
  - Fur: Warm gray #8B7D7B
  - Ears/Paws: Pink #D4A5A5
  - Eyes: Black, shiny, expressive
  - Whiskers: Fine, 6 per side, visible
Distinguishing Features:
  - One tiny notch in left ear (from a childhood adventure)
  - Wears a red thread bracelet on right paw (gift from friend)
Typical Poses:
  - Curious: head tilted, one paw raised
  - Determined: ears forward, whiskers fanned
  - Joyful: ears back, eyes crinkled, paws clasped
  - Scared: ears flat, tail tucked, small
Clothing/Accessories: None (keeps it simple for AI consistency)
Style Keywords: Soft watercolor, gentle textures, warm lighting, storybook illustration, Beatrix Potter meets Jon Klassen
Negative Keywords: Anime, photorealistic, 3D render, harsh lines, saturated colors, scary, dark
```

**Save this as `character-bible.md` in your project folder.** Reference it in every image prompt.

## Creating Prompt Templates for Each Spread

With your spread table and character bible ready, write a prompt template for each spread. Use this structure:

```
[Character reference] + [Setting] + [Action/Emotion] + [Camera Angle] + [Lighting/Time] + [Style Keywords] + [Technical Specs]
```

### Example Prompt for Spread 1 (Pages 4–5)

```
Milo the mouse (warm gray fur #8B7D7B, pink ears/paws, black shiny eyes, tiny notch left ear, red thread bracelet right paw), tiny on top kitchen shelf, morning golden sunlight streaming through window, curious pose head tilted one paw raised, wide angle establishing shot showing full kitchen counter and canyon gap to counter, soft watercolor illustration style, gentle textures, warm lighting, storybook aesthetic Beatrix Potter meets Jon Klassen, high resolution, 8.5x8.5 inch aspect ratio, 300 DPI --no anime, photorealistic, 3D render, harsh lines, saturated colors, dark, scary
```

### Example Prompt for Spread 8 (Pages 18–19)

```
Milo the mouse (consistent character reference), crossing single spaghetti strand like tightrope between shelf and counter, determined pose ears forward whiskers fanned, dramatic low camera angle looking up at Milo, morning light catching spaghetti glisten, soft watercolor illustration, gentle textures, warm lighting, storybook aesthetic, high resolution, 8.5x8.5 inch aspect ratio, 300 DPI --no anime, photorealistic, 3D render, harsh lines, saturated colors, dark, scary
```

**Key consistency tricks:**
- Copy-paste the character description exactly every time
- Use the same style keywords every time
- Only change: setting, action, camera angle, lighting/time
- Keep technical specs (aspect ratio, DPI) identical

## The Storyboard Checklist

Before moving to image generation, verify:

- [ ] Trim size chosen and locked (8.5" x 8.5" recommended)
- [ ] Page count locked (32 pages = 12–14 story spreads)
- [ ] Every spread has text finalized (0–50 words each)
- [ ] Every spread has a visual beat described in one sentence
- [ ] Character bible complete with hex colors and distinguishing features
- [ ] Prompt template written for every spread with consistent character block
- [ ] Negative prompts defined and consistent
- [ ] Aspect ratio matches trim size (1:1 for 8.5" x 8.5")
- [ ] File naming convention decided (e.g., `spread-01-left.png`, `spread-01-right.png`)

**Do not proceed until every box is checked.** The 30 minutes you spend here saves 10+ hours of re-generation later.

## Common Storyboarding Mistakes

| Mistake | Consequence | Fix |
|---------|-------------|-----|
| Starting image generation before text is locked | Images don't match final text; wasted generations | Finish text first |
| Not planning for bleed | White edges on printed book | Add 0.125" bleed to all full-bleed images |
| Inconsistent character descriptions | Character looks different every spread | Use character bible; copy-paste exact description |
| Ignoring gutter (center margin) | Important art gets lost in binding | Keep critical elements 0.5" from center |
| Too many spreads | Book exceeds 32 pages or feels rushed | Cut to 12–14 story spreads |
| Text describes what art shows | Redundant, wastes word budget | Text advances story; art shows context/emotion |

## Next Steps

With your storyboard complete, you have:
1. A production-ready plan that prevents costly mistakes
2. Exact prompts ready for local AI image generation
3. A character bible that guarantees consistency
4. File naming and technical specs locked in

Proceed to **Chapter 2: Local Image Generation** where you'll run these prompts through free, local AI models to create your illustrations.

---

*Part of the KDP Picture Book Creation Guide by Asdale Dynamics, LLC. See [README](../README.md) for full table of contents.*