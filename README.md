# Local AI Image Generation Learning Roadmap
*Three-phase progression from GUI to programmatic control*

---

## Phase 1: Mochi Diffusion - Learn Prompting Fast

**Goal**: Master prompt engineering without subscription limits. Understand what makes good images.

### Setup
1. **Install Mochi Diffusion**
   ```bash
   # Via Homebrew
   brew install --cask mochi-diffusion
   
   # Or download from GitHub releases
   # https://github.com/MochiDiffusion/MochiDiffusion/releases
   ```

2. **Download Core ML Models**
   - Navigate to [Hugging Face Core ML models](https://huggingface.co/apple/coreml-stable-diffusion-2-1-base)
   - Download `split-einsum` variant (best for M2)
   - Typical models to start:
     - `stable-diffusion-2-1-base` (general purpose)
     - `stable-diffusion-xl-base-1.0` (SDXL, higher quality)
   
3. **Organize Models**
   ```
   ~/MochiDiffusion/models/
   ├── stable-diffusion-2-1_split-einsum_compiled/
   │   ├── TextEncoder.mlmodelc
   │   ├── Unet.mlmodelc
   │   ├── VAEDecoder.mlmodelc
   │   └── vocab.json
   └── sdxl-base-1.0_split-einsum_compiled/
       └── (similar structure)
   ```

### Learning Focus
- **Prompt structure**: subject, style, quality modifiers, technical details
- **Negative prompts**: what to avoid
- **Parameter tuning**:
  - Steps (15-30 typically)
  - CFG Scale (7-12 range)
  - Seed control for reproducibility
  - Image dimensions (512x512, 768x768, 1024x1024)
- **Image-to-image**: iterative refinement
- **Strength parameter**: how much to modify source image

### Key Skills to Develop
- Recognize what makes prompts effective
- Understand trade-offs (speed vs quality)
- Build a personal prompt library
- Learn model strengths/weaknesses

### Expected Timeline
2-4 weeks of regular experimentation

---

### Phase 1 Completion Notes ✅

**Setup Adjustments Made**:
- Models stored in `~/Sites/mochi-models/` for easier access
- Model folder path in settings must point to parent folder (`~/Sites/mochi-models/`), not the model itself
- Use `git lfs` to clone models from Hugging Face: `git clone https://huggingface.co/apple/coreml-stable-diffusion-2-1-base`
- Copy `split_einsum/compiled/*` files to your model directory
- Actual model includes: TextEncoder.mlmodelc, Unet.mlmodelc, UnetChunk1.mlmodelc, UnetChunk2.mlmodelc, VAEDecoder.mlmodelc, VAEEncoder.mlmodelc, vocab.json, merges.txt

**Control Mechanisms Mastered**:

**STRENGTH** (0.0 - 1.0) - Image-to-Image only
- `0.0` = barely changes original
- `0.5` = balanced transformation  
- `1.0` = maximum change, nearly ignores original
- **Sweet spot**: 0.3-0.6 for polishing photos, 0.7-0.9 for dramatic changes

**STEPS** (practical: 15-50)
- Number of denoising iterations
- `15-20` = fast, rough quality
- `25-35` = good quality/speed balance (recommended)
- `40+` = marginal improvement, much slower
- Diminishing returns after ~30 steps

**GUIDANCE SCALE** (practical: 5-12)  
- How strictly AI follows your prompt (CFG Scale)
- `5-7` = creative, loose interpretation
- `7-9` = balanced (recommended starting point: 7.5)
- `10-12` = strict adherence to prompt
- `13+` = artifacts, oversaturation, weird colors

**SEED**
- Random number that initializes generation
- Same seed + settings + prompt = identical image
- "random" = different result each time
- Use to reproduce good results or iterate with prompt tweaks

**Mochi Diffusion App Strengths**:
- **Efficient on Mac** - Uses Neural Engine, ~150MB memory footprint
- **Simple interface** - No bloat, reliable native Swift app
- **Low barrier** - No terminal commands after initial setup
- **Fast iterations** - Perfect for learning prompt engineering

**SD 2.1 Model Performance** (December 2022 model):

*What it generates well*:
- **Landscapes** - Mountains, sunsets, nature scenes
- **Architecture** - Buildings, cityscapes, interiors  
- **Objects** - Single items, product shots, still life
- **Animals** - Non-human subjects excel
- **Abstract/artistic styles** - Paintings, concept art, textures
- **Environments** - Fantasy worlds, sci-fi scenes
- **Abstract compositions with people** - Stylized, non-realistic human forms

*Known limitations*:
- **Hands and faces** - Distorted, wrong finger counts, weird proportions
- **People generally** - Struggles with complex anatomy
- **Text generation** - Produces gibberish
- **Photorealistic portraits** - Not this model's strength
- Quality similar to Midjourney v3-v4 era (artistic, limited on humans)

**Recommended Test Prompts**:
```
mountain landscape at golden hour
futuristic city skyline at night
abandoned industrial building, rust and decay
fantasy castle on a cliff
single red apple on wooden table
abstract watercolor painting, blue and purple
vintage camera on desk, shallow depth of field
```

**Avoid Until Phase 2** (need SDXL or better):
- Full-body human portraits
- Multiple people interacting  
- Hands in focus
- Realistic human faces
- Text generation

**Key Learnings**:
- No recurring costs - only electricity and storage (~8GB per model)
- Unlimited generation without subscription anxiety
- Model limitations are training-related, not artificial restrictions
- Prompt engineering skills transfer to better models later
- Focus on model strengths while learning fundamentals
- Aspect ratios: stick to multiples of 64 (512x512, 512x768, 768x512)
- On 8GB M2: 512x512 or 512x768 for best speed/quality balance

**Status**: ✅ Completed - Ready for Phase 2 (ComfyUI)

---

## Phase 2: ComfyUI - Visual Workflow Programming

**Goal**: Understand the full generation pipeline. Build custom workflows without code.

### Setup
1. **Install ComfyUI**
   ```bash
   # Clone repository
   git clone https://github.com/comfyanonymous/ComfyUI.git
   cd ComfyUI
   
   # Create Python virtual environment
   python3 -m venv venv
   source venv/bin/activate
   
   # Install dependencies (Mac-specific)
   pip install torch torchvision torchaudio
   pip install -r requirements.txt
   
   # Launch
   python main.py
   # Access at http://127.0.0.1:8188
   ```

2. **Download Models**
   - Place Stable Diffusion checkpoints in `ComfyUI/models/checkpoints/`
   - Download from:
     - [Civitai](https://civitai.com) - community models
     - [Hugging Face](https://huggingface.co/models?pipeline_tag=text-to-image) - official models
   - Recommended starting models:
     - `sd_xl_base_1.0.safetensors` (SDXL)
     - `realisticVisionV60B1_v51VAE.safetensors` (photorealistic)
     - `dreamshaper_8.safetensors` (artistic)

3. **Additional Resources**
   - VAE models: `ComfyUI/models/vae/`
   - LoRAs: `ComfyUI/models/loras/`
   - ControlNets: `ComfyUI/models/controlnet/`

### Learning Focus
- **Node-based workflow**: visual programming concepts
- **Pipeline components**:
  - Load Checkpoint
  - CLIP Text Encode (prompt processing)
  - KSampler (the actual diffusion process)
  - VAE Decode (latent to image)
  - Save Image
- **Advanced techniques**:
  - LoRA integration (style modifiers)
  - ControlNet (pose/edge guidance)
  - Upscaling workflows (RealESRGAN)
  - Batch processing
  - Multi-pass refinement
- **Workflow composition**: saving/loading custom pipelines

### Key Skills to Develop
- Understand each pipeline component's role
- Debug workflows (check tensor shapes, data flow)
- Optimize for your hardware (reduce VRAM usage)
- Build reusable workflow templates

### Expected Timeline
3-6 weeks to become proficient

---

## Phase 3: Python Scripting - Full Programmatic Control

**Goal**: Automate generation. Integrate into your own projects. No training wheels.

### Core Libraries

#### Diffusers (Primary - Hugging Face)
```bash
pip install diffusers transformers accelerate safetensors
```

#### Supporting Tools
```bash
pip install torch torchvision torchaudio
pip install pillow numpy
pip install huggingface_hub  # Model management
```

### Basic Script Structure

**Simple Text-to-Image**:
```python
from diffusers import StableDiffusionPipeline
import torch

# Load model
model_id = "stabilityai/stable-diffusion-2-1"
pipe = StableDiffusionPipeline.from_pretrained(
    model_id,
    torch_dtype=torch.float16,  # Half precision for speed
    use_safetensors=True
)

# Mac-specific: Use MPS (Metal Performance Shaders)
pipe = pipe.to("mps")

# Generate
prompt = "a serene mountain landscape at sunset, photorealistic"
image = pipe(prompt).images[0]
image.save("output.png")
```

**Image-to-Image**:
```python
from diffusers import StableDiffusionImg2ImgPipeline
from PIL import Image

pipe = StableDiffusionImg2ImgPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16
).to("mps")

init_image = Image.open("source.png").convert("RGB")
init_image = init_image.resize((768, 512))

prompt = "same scene but in winter, snow-covered"
image = pipe(
    prompt=prompt,
    image=init_image,
    strength=0.75,  # How much to modify
    guidance_scale=7.5
).images[0]

image.save("winter_scene.png")
```

### Advanced Patterns

**Batch Generation with Variations**:
```python
import torch
from diffusers import StableDiffusionPipeline

pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16
).to("mps")

base_prompt = "a futuristic cityscape"
variations = [
    "at night with neon lights",
    "during golden hour",
    "in cyberpunk style",
    "abandoned and overgrown"
]

for i, variation in enumerate(variations):
    full_prompt = f"{base_prompt}, {variation}"
    
    # Fixed seed for reproducibility
    generator = torch.Generator("mps").manual_seed(42 + i)
    
    image = pipe(
        prompt=full_prompt,
        generator=generator,
        num_inference_steps=30
    ).images[0]
    
    image.save(f"city_variation_{i:02d}.png")
```

**Parameter Exploration**:
```python
import itertools
from pathlib import Path

# Grid search over parameters
prompts = ["portrait of a wizard", "ancient library"]
cfg_scales = [7.0, 9.0, 12.0]
steps = [20, 30, 50]

output_dir = Path("experiments")
output_dir.mkdir(exist_ok=True)

for prompt, cfg, step in itertools.product(prompts, cfg_scales, steps):
    image = pipe(
        prompt=prompt,
        guidance_scale=cfg,
        num_inference_steps=step
    ).images[0]
    
    # Descriptive filename
    safe_prompt = prompt.replace(" ", "_")[:20]
    filename = f"{safe_prompt}_cfg{cfg}_steps{step}.png"
    image.save(output_dir / filename)
```

**Memory Management for 8GB Mac**:
```python
import gc

# Enable attention slicing for lower memory
pipe.enable_attention_slicing()

# Generate with cleanup
for i in range(10):
    image = pipe(prompt="landscape").images[0]
    image.save(f"image_{i}.png")
    
    # Aggressive cleanup between generations
    del image
    gc.collect()
    torch.mps.empty_cache()
```

### Model Management

**Download Models from Hugging Face**:
```python
from huggingface_hub import snapshot_download

# Download entire model
snapshot_download(
    repo_id="stabilityai/stable-diffusion-2-1",
    local_dir="./models/sd-2-1",
    local_dir_use_symlinks=False
)

# Use local model
pipe = StableDiffusionPipeline.from_pretrained("./models/sd-2-1")
```

**Use Custom/Community Models**:
```python
# Many community models on Civitai can be used via safetensors
from diffusers import StableDiffusionPipeline

pipe = StableDiffusionPipeline.from_single_file(
    "path/to/model.safetensors",
    torch_dtype=torch.float16
).to("mps")
```

### Advanced Techniques

**LoRA Integration**:
```python
from diffusers import StableDiffusionPipeline

pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16
).to("mps")

# Load LoRA weights for style modification
pipe.load_lora_weights("path/to/lora.safetensors")

image = pipe("portrait in anime style").images[0]
```

**ControlNet for Pose/Edge Guidance**:
```python
from diffusers import StableDiffusionControlNetPipeline, ControlNetModel
from PIL import Image

# Load ControlNet
controlnet = ControlNetModel.from_pretrained(
    "lllyasviel/control_v11p_sd15_canny",
    torch_dtype=torch.float16
)

pipe = StableDiffusionControlNetPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    controlnet=controlnet,
    torch_dtype=torch.float16
).to("mps")

# Use edge-detected image as control
control_image = Image.open("canny_edges.png")
image = pipe(
    "a modern building",
    image=control_image
).images[0]
```

**SDXL (Higher Quality)**:
```python
from diffusers import StableDiffusionXLPipeline

pipe = StableDiffusionXLPipeline.from_pretrained(
    "stabilityai/stable-diffusion-xl-base-1.0",
    torch_dtype=torch.float16,
    variant="fp16"
).to("mps")

# SDXL supports dual prompts
image = pipe(
    prompt="a majestic castle",
    prompt_2="highly detailed, 8k resolution",  # Secondary prompt
    negative_prompt="blurry, low quality"
).images[0]
```

### Building Custom Tools

**CLI Image Generator**:
```python
#!/usr/bin/env python3
import argparse
from diffusers import StableDiffusionPipeline
import torch

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("prompt", help="Text prompt")
    parser.add_argument("--output", "-o", default="output.png")
    parser.add_argument("--steps", type=int, default=30)
    parser.add_argument("--cfg", type=float, default=7.5)
    parser.add_argument("--seed", type=int, default=None)
    args = parser.parse_args()
    
    pipe = StableDiffusionPipeline.from_pretrained(
        "stabilityai/stable-diffusion-2-1",
        torch_dtype=torch.float16
    ).to("mps")
    
    generator = None
    if args.seed is not None:
        generator = torch.Generator("mps").manual_seed(args.seed)
    
    image = pipe(
        prompt=args.prompt,
        num_inference_steps=args.steps,
        guidance_scale=args.cfg,
        generator=generator
    ).images[0]
    
    image.save(args.output)
    print(f"Saved to {args.output}")

if __name__ == "__main__":
    main()
```

Usage:
```bash
python generate.py "a cyberpunk cityscape" --output city.png --steps 50 --seed 42
```

**Prompt Library Manager**:
```python
import json
from pathlib import Path
from datetime import datetime

class PromptLibrary:
    def __init__(self, filepath="prompts.json"):
        self.filepath = Path(filepath)
        self.prompts = self._load()
    
    def _load(self):
        if self.filepath.exists():
            return json.loads(self.filepath.read_text())
        return []
    
    def _save(self):
        self.filepath.write_text(json.dumps(self.prompts, indent=2))
    
    def add(self, prompt, tags=None, rating=None, notes=None):
        entry = {
            "prompt": prompt,
            "tags": tags or [],
            "rating": rating,
            "notes": notes,
            "created": datetime.now().isoformat()
        }
        self.prompts.append(entry)
        self._save()
    
    def search(self, tag=None, min_rating=None):
        results = self.prompts
        
        if tag:
            results = [p for p in results if tag in p.get("tags", [])]
        
        if min_rating:
            results = [p for p in results if p.get("rating", 0) >= min_rating]
        
        return results
    
    def get_random(self, tag=None):
        import random
        candidates = self.search(tag=tag)
        return random.choice(candidates) if candidates else None

# Usage
lib = PromptLibrary()
lib.add(
    "a serene mountain lake at dawn, mist rising",
    tags=["landscape", "nature", "dawn"],
    rating=5,
    notes="Works great with CFG 9.0"
)

# Later
best_landscapes = lib.search(tag="landscape", min_rating=4)
```

### Integration Ideas

**Bulk Asset Generation**:
```python
# Generate variations of a character for game assets
character_poses = [
    "standing idle",
    "walking forward",
    "jumping",
    "attacking",
    "defending"
]

base_prompt = "pixel art character, warrior in blue armor"

for pose in character_poses:
    full_prompt = f"{base_prompt}, {pose}, white background"
    # Generate and save...
```

**A/B Testing Prompts**:
```python
# Compare different prompt strategies
prompt_variants = {
    "simple": "a robot",
    "detailed": "a humanoid robot with blue LED eyes, metallic surface",
    "style": "a robot, concept art, trending on artstation",
    "technical": "a robot, 8k, highly detailed, photorealistic, studio lighting"
}

for name, prompt in prompt_variants.items():
    image = pipe(prompt).images[0]
    image.save(f"robot_{name}.png")
```

**Automated Dataset Creation**:
```python
# Generate training data for your own models
objects = ["apple", "banana", "orange", "grape"]
backgrounds = ["wooden table", "marble counter", "grass", "white backdrop"]

for obj in objects:
    for bg in backgrounds:
        prompt = f"a single {obj} on {bg}, product photography"
        # Generate multiple angles/lighting...
```

### Learning Resources

**Essential Documentation**:
- [Diffusers Docs](https://huggingface.co/docs/diffusers)
- [Hugging Face Model Hub](https://huggingface.co/models)
- [Stable Diffusion Compendium](https://stability.ai/research)

**Key Concepts to Master**:
- Diffusion process (forward/reverse)
- Latent space representations
- CLIP text encoding
- Schedulers (DDIM, PNDM, Euler, etc.)
- Guidance scales and classifier-free guidance
- Model architecture variants (v1.5, v2.1, SDXL)

**Optimization for Mac**:
- Metal Performance Shaders (MPS) backend
- Attention slicing for memory
- Model quantization techniques
- Batch size = 1 for 8GB RAM

### Expected Timeline
Ongoing - this becomes your foundation for custom tools

---

## Hardware Reality Check (Your 8GB M2)

### What Works Well
- SD 1.5 models: ~20-30 seconds per image
- SDXL: ~60-90 seconds per image (with optimizations)
- Batch size: 1 only
- Resolution: 512x512 to 768x768 comfortably

### What's Challenging
- SDXL at 1024x1024: slow, may OOM
- Multiple models loaded simultaneously
- Video generation: impractical
- Large LoRA collections

### Optimization Strategies
```python
# Enable all memory optimizations
pipe.enable_attention_slicing()
pipe.enable_vae_slicing()  # For SDXL

# Use lower precision
pipe = pipe.to(torch_dtype=torch.float16)

# Reduce image size initially, upscale later
image = pipe(prompt, height=512, width=512).images[0]
# Then use separate upscaling tool
```

---

## Next Steps After Phase 3

Once comfortable with Python scripting:

1. **Fine-tune models** on your own datasets (DreamBooth, LoRA training)
2. **Build web interfaces** with Gradio or Streamlit
3. **Integrate with other projects** (automated UI mockup generation, etc.)
4. **Experiment with latest research** (new architectures, techniques)
5. **Create custom pipelines** combining multiple models

---

## Resources

### Models
- **Hugging Face**: https://huggingface.co/models
- **Civitai**: https://civitai.com (community models)
- **Core ML Models**: https://huggingface.co/apple (Mac-optimized)

### Communities
- **r/StableDiffusion**: Reddit community
- **Hugging Face Forums**: https://discuss.huggingface.co
- **ComfyUI Discord**: Active help channel

### Tools
- **Mochi Diffusion**: https://github.com/MochiDiffusion/MochiDiffusion
- **ComfyUI**: https://github.com/comfyanonymous/ComfyUI
- **Diffusers**: https://github.com/huggingface/diffusers

---

## Philosophy

This roadmap follows a deliberate progression:
1. **GUI**: Learn what good output looks like
2. **Visual programming**: Understand the pipeline
3. **Code**: Build your own tools

Each phase builds skills for the next. Don't rush - the exploration and reworking in Phase 1 teaches you what actually matters when you get to scripting.
