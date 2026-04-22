---
name: xhs-generative-design
description: "Generative programmatic design engine for Xiaohongshu (XHS). Generates ultra-high-quality, pixel-perfect, text-heavy 3:4 and 16:9 images using HTML/CSS and Playwright, bypassing the 'AI plastic look' and text rendering issues of traditional Diffusion models."
version: 1.0.0
author: Antigravity
category: creative
tags: [design, graphics, typography, social-media, playwright]
risk: safe
---

# Xiaohongshu (XHS) Generative Programmatic Design

## Purpose

To design and export completely deterministic, pixel-perfect, and high-aesthetic images (typically 1080x1440 for Xiaohongshu) completely via code. This method ensures that Chinese and English typography is perfectly rendered, layouts follow exact grid systems, and there is zero "AI artifacting" (no extra fingers, random artifacts, or distorted text).

## When to Use This Skill

- User explicitly requests a "generative programmatic design" or "code-rendered image".
- User needs a poster, cover image, or carousel for **Xiaohongshu (XHS)** with heavy or precise text requirements (titles, bullet points, data points).
- User wants to avoid the "AI plastic sense" typical of Midjourney, DALL-E, or Imagen.
- The aesthetic required is: Dark Minimalist, Brutalism, Deep Tech, Financial/Consulting Dossier, or extremely sleek modern UI.

## How It Works

Instead of calling an image generation API, you write a Python script that boots up a headless Chromium browser using Playwright, injects meticulously crafted HTML/CSS, awaits web fonts to load, and takes a high-DPI screenshot.

### Core Philosophy

The visual philosophy draws upon the principles of the `canvas-design` skill:

- **Geometry & Mathematics**: Use SVG noise (`<feTurbulence>`) and linear-gradient grids to create deep texture.
- **Typography First**: Heavy reliance on Google Fonts like `Space Grotesk`, `Noto Sans SC`, `Inter`, or `Outfit`. Font weights are pushed to extremes (e.g., 900 for giant headers, 400 for subtext).
- **Subtle Ambient Light**: Use radial gradients to simulate neon glows (cyan, emerald, blue) in the deep background.
- **Absolute Placement**: Everything is highly structured. Use flexbox, CSS Grid, and absolute positioning with exact pixels.

### Prerequisites (Python Environment)

If the user does not have a Playwright environment ready, ensure they install it or you set it up for them:

```bash
python3 -m venv venv
source venv/bin/activate
pip install playwright
playwright install chromium
```

## Standard Template Architecture

Use the following Python template when executing this skill:

```python
import asyncio
from playwright.async_api import async_playwright
import os

HTML_TEMPLATE = \"\"\"
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;700;900&family=Noto+Sans+SC:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            margin: 0; padding: 0;
            width: 1080px; height: 1440px; /* XHS 3:4 aspect ratio */
            background: #050505; color: #ffffff;
            font-family: 'Space Grotesk', 'Noto Sans SC', sans-serif;
            position: relative; overflow: hidden;
            display: flex; flex-direction: column;
        }

        /* Tactical Texture Layer */
        .noise {
            position: absolute; top: 0; left: 0; right: 0; bottom: 0;
            background-image: url('data:image/svg+xml;utf8,%3Csvg viewBox=\"0 0 200 200\" xmlns=\"http://www.w3.org/2000/svg\"%3E%3Cfilter id=\"noiseFilter\"%3E%3CfeTurbulence type=\"fractalNoise\" baseFrequency=\"0.85\" numOctaves=\"3\" stitchTiles=\"stitch\"/%3E%3C/filter%3E%3Crect width=\"100%25\" height=\"100%25\" filter=\"url(%23noiseFilter)\"/%3E%3C/svg%3E');
            opacity: 0.05; mix-blend-mode: overlay; z-index: 10; pointer-events: none;
        }

        .grid-bg {
            position: absolute; top: 0; left: 0; right: 0; bottom: 0;
            background-size: 60px 60px;
            background-image:
                linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px);
            z-index: 1;
        }

        .content { z-index: 5; flex: 1; padding: 100px; display: flex; flex-direction: column; }

        {CUSTOM_CSS}
    </style>
</head>
<body>
    <div class="noise"></div>
    <div class="grid-bg"></div>
    <div class="content">
        {BODY}
    </div>
</body>
</html>
\"\"\"

configs = [
    {
        "filename": "xhs_poster_1.png",
        "custom_css": \"\"\"
        /* Add specific styles here */
        .title { font-size: 100px; font-weight: 900; letter-spacing: -2px; }
        \"\"\",
        "body": \"\"\"
        <!-- Add HTML structure here -->
        <div class="title">GENERATIVE DESIGN</div>
        \"\"\"
    }
]

async def main():
    os.makedirs('output', exist_ok=True)
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        # SET device_scale_factor=2 for RETINA / Ultra-HD quality
        page = await browser.new_page(viewport={'width': 1080, 'height': 1440}, device_scale_factor=2)

        for config in configs:
            html = HTML_TEMPLATE.replace('{CUSTOM_CSS}', config['custom_css']).replace('{BODY}', config['body'])
            temp_path = os.path.abspath(f"temp_{config['filename']}.html")
            with open(temp_path, "w", encoding="utf-8") as f:
                f.write(html)

            # Use networkidle to wait for fonts and remote assets
            await page.goto(f"file://{temp_path}", wait_until="networkidle")
            # Force wait for fonts to be ready
            await page.evaluate("document.fonts.ready")
            await asyncio.sleep(1) # Final render breathing room

            out_path = os.path.join('output', config['filename'])
            await page.screenshot(path=out_path)
            print(f"Generated {out_path}")
            os.remove(temp_path)

        await browser.close()

if __name__ == '__main__':
    asyncio.run(main())
```

## Critical Aesthetic Guidelines for Generation

1. **Never use more than 3 main colors**: Background (Dark/Black), Primary Accent (e.g. Electric Blue or Emerald Green), Sub-text (Grey `#a1a1aa`).
2. **Device Scale Factor = 2**: Crucial to ensuring crisp fonts and avoiding pixelation.
3. **Use Sub-elements**: Badges (`div` with borders/pills), data points, tiny geometric decorators (dots, lines) enhance the "data dossier" vibe.
4. **Typographic Hierarchy**: The largest text should be huge (e.g. 100px-250px), the smallest text should be precise (20px-24px, uppercase, wide letter-spacing). This creates high tension.

When executing this skill, customize the CSS and Body in the template, write the script to the user's working directory, execute it, and return the paths of the generated PNGs.
