# Local Image Generation for Picture Books

Generating consistent, high-quality illustrations locally—without subscription fees, internet dependency, or content filters—is the backbone of affordable picture book production. This chapter covers the tools, models, hardware requirements, and step-by-step workflows to produce 300 DPI, KDP-ready artwork on your own machine.

## Why Local Generation?

| Factor | Cloud APIs (Midjourney, DALL-E 3) | Local (Stable Diffusion, Flux) |
|--------|-----------------------------------|--------------------------------|
| Cost per image | $0.04–$0.12 | $0.00 (electricity only) |
| 32-page book estimate | $40–$120+ | $0.00 |
| Consistency tools | Limited (seed, --cref) | Full (ControlNet, LoRA, IP-Adapter) |
| Privacy | Uploads to servers | Never leaves your machine |
| Content filters | Strict, unpredictable | You control |
| Offline work | Impossible | Native |
| Iteration speed | Rate-limited | Unlimited |

**Bottom line:** A 32-page picture book needs 20–30 final illustrations plus variations. At cloud prices, that's $50–$150 per book *before* you have a single print-ready file. Local generation removes that barrier entirely.

## Hardware Requirements

### Minimum (Works, Slow)

| Component | Spec | Notes |
|-----------|------|-------|
| GPU | NVIDIA 8GB VRAM (RTX 3060 12GB ideal) | AMD works via DirectML/ROCm; Apple Silicon via Metal |
| RAM | 16 GB system RAM | 32 GB recommended for large batches |
| Storage | 50 GB free SSD | Models + outputs + ControlNet models |
| OS | Windows 10/11, Linux, macOS 13+ | Windows easiest for CUDA; macOS for Metal |

### Recommended (Comfortable Speed)

| Component | Spec |
|-----------|------|
| GPU | NVIDIA RTX 3060 12GB / 4060 Ti 16GB / 3090 24GB |
| RAM | 32–64 GB |
| Storage | 100+ GB NVMe SSD |

### Apple Silicon (M1/M2/M3)

- Unified memory acts as VRAM: 16 GB minimum, 32 GB recommended
- Use **Draw Things** (free, Mac App Store) or **DiffusionBee** for native Metal performance
- No NVIDIA GPU needed; runs entirely on Neural Engine + GPU

## Software Stack: Automatic1111 WebUI

**Automatic1111** (stable-diffusion-webui) is the most feature-complete, community-supported local interface. It runs on Windows, Linux, and macOS (via Docker or native).

### Installation (Windows/Linux)

```bash
# 1. Install prerequisites
# Windows: Git, Python 3.10.11 (exact version), Visual C++ Build Tools
# Linux: git, python3.10, python3.10-venv, wget

# 2. Clone the repo
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui

# 3. Run once to download dependencies (takes 10–20 min)
./webui.sh          # Linux/macOS
webui.bat           # Windows

# 4. Access at http://localhost:7860
```

### Installation (macOS Native - Easier)

Download **Draw Things** from the Mac App Store (free). It bundles Stable Diffusion, Flux, ControlNet, and LoRA support with a native SwiftUI interface. No terminal required.

### Essential Extensions (Install via Extensions tab → Available → Load from)

| Extension | Purpose | Install Command |
|-----------|---------|-----------------|
| ControlNet | Pose, composition, depth control | `https://github.com/Mikubill/sd-webui-controlnet` |
| ADetailer | Auto face/hand/character fix | `https://github.com/Bing-su/adetailer` |
| Regional Prompter | Different prompts per image region | `https://github.com/hako-mikan/sd-webui-regional-prompter` |
| Aspect Ratio Selector | Easy 1:1, 3:4, 4:3, 16:9 buttons | `https://github.com/thomasasfk/sd-webui-aspect-ratio-helper` |

After installing extensions: **Apply and restart UI** button → wait for model downloads.

## Models for Picture Book Illustration

### Base Models (SDXL / SD 1.5 / Flux)

| Model | Strengths | Best For | Size |
|-------|-----------|----------|------|
| **Juggernaut XL v9/v10** | Photorealistic to illustrative, great consistency | All-around, character consistency | ~6.9 GB |
| **DreamShaper XL** | Strong artistic styles, watercolor, storybook | Soft illustration styles | ~6.9 GB |
| **BluePencil XL** | Line art, coloring book, sketch styles | Line work + color workflow | ~6.9 GB |
| **Flux Dev / Schnell** | Best prompt adherence, text rendering | Complex scenes, typography integration | ~23 GB (Dev) / ~12 GB (Schnell) |
| **Pony Diffusion V6 XL** | Character consistency, anime/semi-real | Character-driven stories | ~6.9 GB |

**Recommendation for beginners:** **Juggernaut XL v10** + **DreamShaper XL**. Download both `.safetensors` files to `models/Stable-diffusion/`.

### LoRA Models (Character Consistency)

LoRAs (Low-Rank Adaptation) are small (~100–500 MB) models trained on a specific character or style. **Train one for your main character.**

#### Training Your Character LoRA (Kohya_ss)

1. Prepare 15–25 reference images of your character (consistent angle, lighting, style)
2. Caption each image with a text file (same name, `.txt` extension)
3. Use Kohya_ss GUI or CLI to train

```bash
# Quick CLI example (adjust paths)
python train_network.py \
  --pretrained_model_name_or_path="models/Stable-diffusion/juggernaut_xl_v10.safetensors" \
  --train_data_dir="data/milo_dataset" \
  --output_dir="models/Lora" \
  --output_name="milo_character" \
  --resolution=1024,1024 \
  --network_module=networks.lora \
  --network_dim=32 \
  --network_alpha=32 \
  --learning_rate=1e-4 \
  --lr_scheduler=constant \
  --max_train_steps=1500 \
  --save_every_n_steps=500 \
  --mixed_precision=fp16 \
  --optimizer_type=AdamW8bit
```

**Result:** `milo_character.safetensors` (~200 MB) in `models/Lora/`. Add to prompts with `<lora:milo_character:0.8>`.

#### Alternative: IP-Adapter (No Training)

If you can't train a LoRA, use **IP-Adapter** (included in ControlNet extension) to inject character reference images directly into generation.

1. Enable ControlNet → Unit 0
2. Control Type: **IP-Adapter**
3. Preprocessor: **ip-adapter_clip_sd15** (or `ip-adapter_clip_sdxl` for SDXL)
4. Model: `ip-adapter_sd15.safetensors` (download from ControlNet model repo)
5. Drop your character reference image in the ControlNet input
6. Control Weight: 0.6–0.8

**Trade-off:** LoRA = more consistent, faster per image. IP-Adapter = no training needed, works with any reference image.

## Prompt Engineering for Consistency

### The Master Prompt Structure

```
[Character LoRA/IP-Adapter] [Character Description] [Setting] [Action/Pose] [Camera] [Lighting/Time] [Style Keywords] [Technical] [Negative]
```

### Concrete Example (Spread 1 from Storyboarding)

**Positive Prompt:**
```
<lora:milo_character:0.85> Milo the mouse, warm gray fur #8B7D7B, pink ears and paws, black shiny expressive eyes, tiny notch in left ear, red thread bracelet on right paw, tiny on top kitchen shelf, morning golden sunlight streaming through window, curious pose head tilted one paw raised, wide angle establishing shot showing full kitchen counter and canyon gap to counter, soft watercolor illustration style, gentle textures, warm lighting, storybook aesthetic Beatrix Potter meets Jon Klassen, high resolution, 8.5x8.5 inch aspect ratio, 300 DPI, masterpiece, best quality
```

**Negative Prompt:**
```
anime, photorealistic, 3d render, 3d model, octane render, unreal engine, unity, blender, harsh lines, thick outlines, saturated colors, neon, dark, scary, horror, grotesque, deformed, mutated, ugly, bad anatomy, extra limbs, missing limbs, floating limbs, disconnected limbs, mutation, mutilated, poorly drawn face, poorly drawn hands, poorly drawn feet, watermark, text, title, signature, username, blurry, low quality, low resolution, pixelated, jpeg artifacts, compression artifacts
```

### Style Keywords That Work for Picture Books

| Style | Positive Keywords | Negative Keywords |
|-------|-------------------|-------------------|
| Soft Watercolor | watercolor, wet-on-wet, pigment bleed, paper texture, soft edges, translucent layers | hard edges, cel shaded, flat color, digital art, crisp lines |
| Storybook Classic | storybook illustration, children's book art, Beatrix Potter, Arnold Lobel, gentle, whimsical, nostalgic | modern, edgy, gritty, cyberpunk, neon |
| Textured Gouache | gouache, matte finish, visible brushstrokes, opaque watercolor, textured paper | glossy, shiny, plastic, airbrushed |
| Pencil + Watercolor | pencil sketch underdrawing, watercolor wash, graphite texture, loose lines | clean lineart, vector, flat |

**Pick ONE style and use its keywords every single time.** Mixing styles breaks consistency.

## Generation Settings for KDP-Ready Output

### Resolution and Aspect Ratio

| Trim Size | Aspect Ratio | Generation Resolution | Final DPI |
|-----------|--------------|----------------------|-----------|
| 8.5" x 8.5" | 1:1 | 2560 x 2560 (SDXL) / 3072 x 3072 (Flux) | 300+ |
| 8.5" x 11" | 17:22 ≈ 3:4 | 2304 x 3072 | 300+ |
| 11" x 8.5" | 22:17 ≈ 4:3 | 3072 x 2304 | 300+ |
| 8" x 10" | 4:5 | 2400 x 3000 | 300+ |

**Why generate larger than needed?** SDXL native is 1024x1024. Upscaling 2x–3x with a good upscaler gives cleaner detail than generating at 3000px directly.

### Recommended Settings (SDXL / Automatic1111)

| Setting | Value |
|---------|-------|
| Sampling Method | DPM++ 2M Karras / Euler a |
| Sampling Steps | 25–30 (SDXL) / 20–25 (SD 1.5) |
| CFG Scale | 5–7 (SDXL) / 7–9 (SD 1.5) |
| Width / Height | Per trim size table above |
| Batch Count | 4–8 (generate variations) |
| Batch Size | 1 (VRAM permitting) |
| Seed | -1 (random) for exploration; lock seed for final |
| Hires. Fix | **Enabled** |
| Hires Steps | 15–20 |
| Upscaler | 4x-UltraSharp / 4x-NMKD-Siax_200k / ESRGAN_4x |
| Hires Upscale | 2 (for 1024→2048) or 3 (1024→3072) |
| Denoising Strength | 0.3–0.5 |

### ControlNet Settings for Composition Control

For each spread, use **one ControlNet unit** to lock composition:

| Spread Type | Control Type | Preprocessor | Model | Weight |
|-------------|--------------|--------------|-------|--------|
| Establishing shot | Depth | depth_leres / depth_midas | control_v11f1p_sd15_depth / control_xl_depth | 0.8–1.0 |
| Character close-up | OpenPose | openpose_full | control_v11p_sd15_openpose / control_xl_openpose | 0.8–1.0 |
| Specific layout | Canny | canny | control_v11p_sd15_canny / control_xl_canny | 0.6–0.8 |
| Character reference | IP-Adapter | ip-adapter_clip_sdxl | ip-adapter_sdxl | 0.6–0.8 |

**Workflow:** Create a rough layout sketch (even stick figures) for each spread → use as ControlNet input → generate. This guarantees the composition matches your storyboard.

## Batch Generation Workflow

### 1. Prepare Spread Inputs

Create a folder structure:

```
project/
├── character-bible.md
├── spreads/
│   ├── spread-01/
│   │   ├── layout-sketch.png       # Rough composition for ControlNet
│   │   ├── prompt.txt              # Positive prompt
│   │   ├── negative.txt            # Negative prompt
│   │   └── settings.json           # Generation settings
│   ├── spread-02/
│   │   └── ...
│   └── ...
├── outputs/
│   ├── spread-01/
│   ├── spread-02/
│   └── ...
└── final/
    ├── spread-01-left.png
    ├── spread-01-right.png
    └── ...
```

### 2. Generate via Automatic1111 API (Scriptable)

```python
# generate_batch.py
import requests
import json
import base64
from pathlib import Path

URL = "http://localhost:7860/sdapi/v1/txt2img"
SPREADS_DIR = Path("spreads")
OUTPUTS_DIR = Path("outputs")
OUTPUTS_DIR.mkdir(exist_ok=True)

def read_prompt(spread_dir, name):
    return (spread_dir / name).read_text().strip()

def encode_image(image_path):
    with open(image_path, "rb") as f:
        return base64.b64encode(f.read()).decode()

for spread_dir in sorted(SPREADS_DIR.iterdir()):
    if not spread_dir.is_dir():
        continue
    
    out_dir = OUTPUTS_DIR / spread_dir.name
    out_dir.mkdir(exist_ok=True)
    
    prompt = read_prompt(spread_dir, "prompt.txt")
    negative = read_prompt(spread_dir, "negative.txt")
    settings = json.loads(read_prompt(spread_dir, "settings.json"))
    
    # ControlNet input
    controlnet_image = None
    layout = spread_dir / "layout-sketch.png"
    if layout.exists():
        controlnet_image = encode_image(layout)
    
    payload = {
        "prompt": prompt,
        "negative_prompt": negative,
        "steps": settings.get("steps", 25),
        "cfg_scale": settings.get("cfg_scale", 6),
        "sampler_name": settings.get("sampler", "DPM++ 2M Karras"),
        "width": settings.get("width", 2560),
        "height": settings.get("height", 2560),
        "batch_size": 1,
        "n_iter": settings.get("batch_count", 6),
        "seed": -1,
        "enable_hr": True,
        "hr_scale": settings.get("hr_scale", 2),
        "hr_upscaler": settings.get("hr_upscaler", "4x-UltraSharp"),
        "hr_second_pass_steps": settings.get("hr_steps", 15),
        "denoising_strength": settings.get("denoising", 0.4),
        "alwayson_scripts": {
            "controlnet": {
                "args": [{
                    "input_image": controlnet_image,
                    "module": settings.get("cn_module", "depth_midas"),
                    "model": settings.get("cn_model", "control_xl_depth"),
                    "weight": settings.get("cn_weight", 0.9),
                    "guidance_start": 0,
                    "guidance_end": 1,
                    "control_mode": "ControlNet is more important",
                }] if controlnet_image else []
            }
        }
    }
    
    print(f"Generating {spread_dir.name}...")
    response = requests.post(URL, json=payload)
    response.raise_for_status()
    result = response.json()
    
    for i, img_b64 in enumerate(result["images"]):
        img_data = base64.b64decode(img_b64)
        (out_dir / f"{spread_dir.name}-var-{i:02d}.png").write_bytes(img_data)
    
    print(f"  Saved {len(result['images'])} variations to {out_dir}")

print("Batch generation complete.")
```

Run: `python generate_batch.py`

### 3. Select and Refine

For each spread, review variations in `outputs/spread-XX/`. Pick the best 1–2. If needed:
- Re-run with locked seed + higher denoising for refinement
- Use **ADetailer** (enabled in extensions) to fix faces/hands automatically
- Use **img2img** with low denoising (0.1–0.2) for minor tweaks

### 4. Final Crop and Split

For a spread across two pages (left + right), you have two options:

**Option A: Generate full spread, split in post**
- Generate at 2:1 aspect ratio (e.g., 5120 x 2560 for 8.5" x 8.5")
- Split down the middle in Photoshop/GIMP
- Add 0.125" bleed on outer edges only

**Option B: Generate left and right separately (Recommended)**
- Two prompts per spread: `... left page ...` and `... right page ...`
- Each at 1:1 aspect (2560 x 2560)
- Guarantees gutter-safe composition
- More control over page-turn reveals

**Gutter safety rule:** Keep critical elements (faces, text, key action) **≥ 0.5 inches from the center gutter**. For 8.5" x 8.5" at 300 DPI: 150 pixels from center.

## Upscaling for Print Quality

Even with Hires. Fix, final files may need additional upscaling for 300 DPI at trim size.

### Free Local Upscalers

| Tool | Install | Best For |
|------|---------|----------|
| **Real-ESRGAN (CLI)** | `pip install realesrgan` | Batch, general purpose |
| **Upscayl (GUI)** | Download from upscayl.org | Visual comparison, model selection |
| **ChaiNNer (Node-based)** | Download from chainner.app | Complex pipelines, multiple models |
| **Automatic1111 Extras tab** | Built-in | Single images, quick |

### Real-ESRGAN Batch Command

```bash
# Install
pip install realesrgan

# Upscale all finals 2x with anime-optimized model (works well for illustration)
realesrgan-ncnn-vulkan -i final/ -o final_upscaled/ -n realesrgan-x4plus-anime -s 2

# Or use the Python API for more control
```

**Model recommendations:**
- `realesrgan-x4plus-anime` — best for watercolor/illustration
- `4x-UltraSharp` — best for mixed styles (download `.pth`, place in `realesrgan/weights/`)

## Quality Control Checklist

Before moving to formatting, verify every final illustration:

- [ ] **Resolution:** ≥ 2550 x 2550 px for 8.5" x 8.5" at 300 DPI (with bleed)
- [ ] **Character consistency:** Same fur color, markings, proportions across all spreads
- [ ] **Style consistency:** Same brush texture, color palette, line quality
- [ ] **Gutter safety:** No critical elements within 150 px of center (for spread images)
- [ ] **Bleed:** 0.125" (38 px at 300 DPI) extra on all outer edges
- [ ] **Color space:** sRGB (KDP requires sRGB; convert if working in Adobe RGB)
- [ ] **File format:** PNG (lossless) for archival; convert to JPEG quality 95+ for upload
- [ ] **File naming:** `spread-01-left.png`, `spread-01-right.png`, `spread-02-left.png`...
- [ ] **No artifacts:** Check for AI hallucinations (extra fingers, duplicated objects, garbled text)

## Common Generation Problems and Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| Character drifts across spreads | LoRA weight too low / IP-Adapter weight too low | Increase LoRA to 0.9–1.0; IP-Adapter to 0.8 |
| Faces/hands distorted | SDXL weakness at small scale | Enable ADetailer; generate larger + crop |
| Composition ignores layout sketch | ControlNet weight too low / wrong preprocessor | Weight 0.8–1.0; match preprocessor to model |
| Colors shift between generations | No fixed seed / VAE issues | Lock seed for finals; use same VAE (default SDXL VAE) |
| Bleed area empty | Generated at exact trim size | Generate larger (add 10% margin) then crop |
| Gutter cuts off art | Generated full spread without gutter margin | Generate left/right separate; keep 0.5" margin |
| Text appears in image | Model hallucinating text | Add `text, title, watermark, signature` to negative prompt |

## Next Steps

You now have a folder of final, print-ready illustrations:
- Consistent character and style
- Correct resolution and bleed
- Properly named and organized

Proceed to **Chapter 3: KDP Formatting Specs** to assemble these into a print-ready PDF interior and cover.

---

*Part of the KDP Picture Book Creation Guide by Asdale Dynamics, LLC. See [README](../README.md) for full table of contents.*