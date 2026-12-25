# rainy-effect
Build a complete, single-page client-side web application using HTML5, CSS3, and vanilla JavaScript (no heavy external frameworks required) that transforms any uploaded image into a looping, 1-bit monochrome (pure black `#000000` and pure white `#FFFFFF`) pixel-art GIF with falling rain and dispersing particles.

### 1. Visual Aesthetic & UI Design
- **Theme:** Minimalist dark-mode brutalist / retro-terminal aesthetic (`#0a0a0a` background, `#141414` panels, `1px solid #2a2a2a` borders, crisp monospace typography, and `#ffffff` accents).
- **Layout:** 
  - **Left/Top Control Panel:** Drag-and-drop image upload zone, real-time adjustment sliders, preset buttons, and export buttons.
  - **Main Viewport:** Centered HTML5 `<canvas>` preview showing the live animated loop at crisp pixelated scaling (`image-rendering: pixelated`).

### 2. Core Image Processing Pipeline (HTML5 Canvas)
When a user uploads an image (PNG, JPG, WEBP):
1. **Downscaling & Pixelation:** Resize the image onto an offscreen canvas based on a "Pixel Resolution / Grid Width" setting (default `240px` wide, maintaining aspect ratio) so every pixel looks chunky and deliberate.
2. **Pre-processing Adjustments:** Apply user-controlled **Brightness**, **Contrast**, and **Invert Colors** (so users can easily ensure dark backgrounds become pure `#000000` and subjects stand out in `#FFFFFF`).
3. **1-Bit Dithering Engine:** Implement multiple selectable 1-bit dithering algorithms operating strictly on `#000000` and `#FFFFFF`:
   - **Atkinson Dithering** (default — ideal for high-contrast stippled pixel art)
   - **Floyd-Steinberg Dithering**
   - **Bayer 4x4 Ordered Dithering**
   - **Hard Threshold** (no dithering, pure binary cutoff)

### 3. Procedural Animation Engine (12-Frame Seamless Loop)
Render a continuous animation loop (default 12 frames at ~20–24 FPS, ~50ms per frame) combining three layers on a pure `#000000` background:
1. **Base Dithered Subject:** The processed 1-bit image, with an optional subtle 1-pixel vertical breathing/bobbing motion across the loop.
2. **Edge & Wind Particle Dispersion:** 
   - Detect edge pixels or bright pixels near the outer silhouette/lower half of the subject.
   - Generate floating 1x1 white pixels that drift outward and upward/diagonal (controlled by a "Wind Angle" and "Dissolve Intensity" slider) and fade out by randomly dropping pixels over the loop cycle so the animation loops seamlessly without a hard reset jump.
3. **Diagonal 1-Bit Rain Streaks:**
   - Render crisp 1-pixel-wide diagonal white lines (`#FFFFFF`) falling across the canvas at a customizable angle and density.
   - Ensure rain particle positions wrap seamlessly across the 12-frame loop (`frameIndex / totalFrames`) so there is zero stutter when the GIF repeats.

### 4. Interactive Controls (Real-Time Updates)
Include clean sliders and toggles that update the live preview immediately:
- **Pixel Width:** `120px` to `400px` (default `240px`)
- **Dither Mode:** Dropdown (`Atkinson`, `Floyd-Steinberg`, `Bayer 4x4`, `Threshold`)
- **Contrast & Threshold:** Sliders (`-100` to `+100`)
- **Invert Image:** Toggle switch (critical for turning light-background photos into white-on-black silhouettes)
- **Rain Density & Angle:** Sliders for streak count and slant angle
- **Particle Dissolve Amount:** Slider (`0%` to `100%`)
- **Animation Speed (FPS):** Slider (`10 FPS` to `30 FPS`)

### 5. Export Functionality
- **Download Animated GIF:** Integrate `gif.js` (via CDN, handling the web worker cleanly via Blob URL so it works locally without CORS errors) to encode all frames of the loop into a downloadable `.gif` file at an upscaled crisp resolution (e.g., 2x or 3x nearest-neighbor scaling so social media platforms like X/Twitter don't blur the pixels).
- **Download Static PNG:** Button to save the current single dithered frame as a crisp `.png`.

### 6. Code Structure & Quality
- Organize cleanly into `index.html`, `styles.css`, and `app.js` (or modular JS files `dither.js`, `animator.js`, `exporter.js`).
- Include a built-in sample silhouette/portrait drawn procedurally on load so the user immediately sees the rain and particle effect working before even uploading an image.
- Ensure zero console errors and smooth 60fps UI responsiveness even while encoding GIFs (show a clean progress indicator during GIF export).
