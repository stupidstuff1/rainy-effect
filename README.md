# Upgrade Specification: Rain Collision Splashes & Right-Drifting Stray Pixels

Update the existing 1-bit monochrome (`#000000` and `#FFFFFF`) rainy-effect web application so that falling rain physically interacts with the dithered subject, foreground rain still passes over the subject, and stray pixels detach from the object and drift to the right—matching a hand-drawn 12-frame seamless pixel-art loop.

---

## 1. Subject Collision Mask & Edge Detection
Before rendering the animation frames, analyze the processed 1-bit dithered subject grid (`width × height` binary array where `1` = white subject pixel `#FFFFFF` and `0` = black background `#000000`):
1. **Surface / Top-Edge Mask (`surfaceMask`):** Identify white pixels (`1`) that have a black pixel (`0`) directly above them `(x, y - 1)` or diagonally above-left `(x - 1, y - 1)`. These represent exposed upper surfaces of the object where raindrops can physically land.
2. **Right-Side Silhouette Mask (`rightEdgeMask`):** Identify white pixels (`1`) that are either:
   - Directly adjacent to black space on their right `(x + 1, y) == 0`, OR
   - Within 2–4 pixels of the right-facing outer contour of the subject (so both edge pixels and loose stippled dither dots near the right side can detach).

---

## 2. Two-Layer Rain System (Colliding Rain vs. Foreground Pass-Through Rain)
Split the total rain streaks into two distinct depth layers while keeping 100% pure `#FFFFFF` 1-pixel rendering and deterministic loop wrapping across `totalFrames` (default `12` frames):

### A. Colliding Rain Layer (~60% of rain streaks)
- **Ray-Marched Collision Check:** For each colliding raindrop moving along its angle vector `(dx, dy)`, trace its path step-by-step per pixel from the top of the canvas downward.
- **Impact Detection:** If the raindrop's leading tip enters a cell where `subjectGrid[x][y] == 1` (and especially when hitting near a `surfaceMask` pixel, or based on a configurable collision probability so dense white areas don't block 100% of drops unnaturally):
  1. **Clip the Streak:** Terminate the rain streak immediately at the exact `(impactX, impactY)` coordinate so the streak never draws through the interior of the object below that point.
  2. **Trigger a 1-Bit Splash:** Spawn a pixel splash event anchored at `(impactX, impactY - 1)` starting at that exact frame.

### B. Foreground Pass-Through Rain Layer (~40% of rain streaks)
- **Unobstructed Rendering:** Render these streaks completely on top of the subject layer without collision clipping.
- **Visual Contrast:** Give foreground streaks slightly longer or faster-moving 1-pixel diagonal lines so they create clear depth—making the subject sit *inside* the rainstorm rather than behind a flat rain curtain.

---

## 3. Procedural 1-Bit Rain Splash Animation
When a colliding raindrop hits an object pixel at `(impactX, impactY)` on frame `t0`:
- **3-Frame Micro-Animation (Modulo `totalFrames` so splashes wrap cleanly across the loop boundary):**
  - **Frame `t0` (Impact):** Draw a 2-pixel horizontal white crown at `(impactX - 1, impactY - 1)` and `(impactX + 1, impactY - 1)`.
  - **Frame `t0 + 1` (Burst):** Move 2 to 3 single `1x1` white pixels upward and outward (`(impactX - 2, impactY - 3)`, `(impactX + 2, impactY - 3)`, and optionally `(impactX, impactY - 4)`).
  - **Frame `t0 + 2` (Dissipate):** Scatter 1–2 faint `1x1` white pixels slightly wider and lower (`(impactX - 3, impactY - 2)`, `(impactX + 3, impactY - 2)`) before vanishing completely on `t0 + 3`.
- **No Blur or Anti-Aliasing:** Every splash droplet must be a crisp, single `1x1` `#FFFFFF` pixel with zero alpha transparency.

---

## 4. Right-Drifting Stray Object Particles (Wind Erosion Effect)
Create a continuous stream of stray `1x1` white pixels detaching from the subject and blowing to the right:
1. **Spawn Source:** Sample anchor points from `rightEdgeMask` (concentrating slightly more on the middle and lower-right silhouette of the subject, plus occasional stray stipple dots from the left/top edges that blow *across* the object toward the right).
2. **Trajectory & Motion:**
   - Each stray pixel starts at its anchor `(x0, y0)` on a deterministic phase offset `phase ∈ [0, totalFrames - 1]`.
   - Over its lifespan (`6` to `12` frames, wrapped modulo `totalFrames`), move the pixel predominantly **to the right** (`+X` direction, e.g., `1.5` to `4` pixels per frame depending on the Wind Drift slider) with subtle vertical wave turbulence (`±1` pixel sinusoidal or pseudo-random jitter in `Y`).
3. **Erosion & Fade-Out (1-Bit Stipple Decay):**
   - Because 1-bit pixel art cannot use opacity/alpha fade, simulate fading out by **probabilistically dropping pixels** as their distance from the object increases (e.g., 100% visible near the object, 60% visible mid-flight, 20% visible far right, 0% at the end of their cycle).
   - Optionally leave a subtle 1-pixel "notch" (`#000000`) at the original `(x0, y0)` edge pixel during the first 2 frames after a particle detaches so it looks like the pixel physically broke off from the body.

---

## 5. New UI Controls & Real-Time Parameters
Add the following controls to the existing dark retro-terminal control panel, updating the live canvas and GIF exporter immediately:
- **Rain Collision / Splash Rate (`0%` to `100%`, default `75%`):** Controls what percentage of rain streaks collide and splash on the object versus passing through in front.
- **Splash Size / Intensity (`1` to `3`, default `2`):** Adjusts how high and wide the 1-bit splash droplets bounce on impact.
- **Right Wind Drift (`0` to `100%`, default `65%`):** Controls the horizontal speed and travel distance of stray object pixels flying to the right.
- **Stray Particle Density (`0` to `100%`, default `50%`):** Controls how many stray pixels detach from the subject's right silhouette.

---

## 6. Seamless Loop & Export Integrity
- **Deterministic Seeding:** Use a seeded pseudo-random number generator (PRNG) so that every frame `f` from `0` to `totalFrames - 1` produces the exact same particle positions on repeat cycles—guaranteeing zero visual jump or pop when the exported `.gif` loops.
- **GIF Export Compatibility:** Ensure the `gif.js` exporter captures the exact same colliding rain, pixel splashes, foreground rain, and right-drifting stray pixels at the upscaled nearest-neighbor resolution.
