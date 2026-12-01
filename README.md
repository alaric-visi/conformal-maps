# Conformal Maps

A collection of five self-contained, zero-dependency **WebGL2 / GLSL ES 3.00** interactive mathematical animations that map procedural 2D scenes onto infinite conformal tilings of the complex plane.

Each visualization lives in a single standalone HTML file with embedded CSS, JavaScript, and fragment shaders—requiring no build step, bundler, or external libraries.

---

## Animations

### 1. Conformal Bloom ([`bloom.html`](bloom.html))

![Conformal Bloom](screenshots/bloom.png)

Procedural botanical flowers arranged in an infinite conformal spiral.

- **Conformal modes:** Droste spiral ($\log z$), Double spiral ($\log\frac{z-a}{z+a}$), Quad bloom ($\log\frac{z^2-a^2}{z^2+a^2}$)
- **Procedural geometry:** Multi-layered floral cells composed of tapered elliptical sepals, outer and inner gilded petals, a rose-curve halo ($r = 0.43 + 0.03\cos(2n\theta \pm 0.9t)$), and a 70-floret seed head arranged via Vogel's phyllotaxis using the golden angle ($\gamma \approx 2.39996323\text{ rad}$).
- **Animation:** A traveling bloom wave opens and closes flowers across rings (`uDay`) while florets twinkle in golden-angle order and tiles drift along the spiral (`uPhase`).
- **Palettes:** `Coral`, `Sakura`, `Lotus`, `Marigold` (each with light and dark variants).

---

### 2. Conformal Cosmos ([`cosmos.html`](cosmos.html))

![Conformal Cosmos](screenshots/cosmos.png)

A deep-space conformal tiling where each cell renders one of four animated geometric glyphs with additive neon glow in dark mode and crisp ink strokes in light mode.

- **Conformal modes:** Droste spiral, Double spiral, Quad bloom
- **Procedural glyphs** (selected per physical tile via a period-invariant hash):
  1. **Self-drawing spirographs:** Hypotrochoid curves evaluated over 150 line segments (`sdSeg`) with an animated glowing pen head and fading trail (`uDay`).
  2. **Nested star polygons $\{k/m\}$:** Counter-rotating star polygons ($k \in \{5,7,8,9\}$) with a pulsing vertex ring.
  3. **Polar rose curves:** Dual-layer $r = R\cos(k\theta)$ curves overlaid on faint logarithmic spiral arms.
  4. **Atomic orbits:** Three tilted elliptical orbits with traveling electrons around a rotating 3-nucleon core.
- **Background:** Drifting trigonometric nebula wash and twinkling per-cell starfield.
- **Palettes:** `Cosmos`, `Aurora`, `Ember`, `Ink`.

---

### 3. Conformal Engraving ([`engraving.html`](engraving.html))

![Conformal Engraving](screenshots/engraving.png)

A multi-scale Flower of Life and Seed of Life woodcut/etching mapped onto a **hexagonal conformal lattice**.

- **Conformal modes:** Droste spiral, Double spiral, Quad bloom
- **Lattice geometry:** Unlike the other four pieces (which use a square lattice), `engraving.html` maps the complex logarithm onto a hexagonal basis $e_1 = (1, 0)$, $e_2 = (\frac{1}{2}, \frac{\sqrt{3}}{2})$, evaluating a $5 \times 5$ neighborhood around each point.
- **Procedural detail:** Overlapping breathing circles ($R = 1/\sqrt{3} \approx 0.57735$), concentric rippling hatch lines inside circle-intersection lenses (`uDay`), rotating 6-petal Seed of Life rosettes at every cell center, triple-junction ink dots, and screen-space paper grain.
- **Recursive depth (`uDepth` 1–3):** Ghosted sub-lattices at $2\times$ and $4\times$ density rotated by $30^\circ$ ($0.5236\text{ rad}$) per layer, smoothly faded out as screen-space scale shrinks.
- **Palettes:** `Sumi`, `Vermilion`, `Blueprint`, `Sepia`.

---

### 4. Conformal Sunrise ([`sunrise.html`](sunrise.html))

![Conformal Sunrise](screenshots/sunrise.png)

A conformal mosaic of miniature ocean sunrises oriented radially away from the singularity, with alternating tiles mirrored across the spiral.

- **Conformal modes:** Droste spiral, Double spiral
- **Procedural scene:** Each cell runs a continuous circadian cycle (`uDay`) transitioning from midnight to dawn to noon:
  - Atmospheric sky gradient with horizon glow and twinkling stars that fade at dawn.
  - 12-wedge rotating sunbeams, SDF-blended (`smin`) drifting clouds with lit undersides, and a sun disc with synthwave-style horizontal cut-out bands near the horizon.
  - Animated sea with depth darkening, horizon rim line, and shimmering specular sun reflections.
- **Palettes:** `Dawn`, `Synthwave`, `Woodblock`, `Arctic`.

---

### 5. Conformal Turtles ([`turtles.html`](turtles.html))

![Conformal Turtles](screenshots/turtles.png)

An Escher-inspired conformal tiling of animated swimming sea turtles drifting continuously through the spiral.

- **Conformal modes:** Droste spiral, Double spiral
- **Procedural anatomy:** Constructed entirely from smooth-minimum (`smin`) elliptical signed distance fields (`shellSDF` and `limbsSDF`): head, neck, curved sweeping front flippers, rear flippers, and tail, all driven by a per-turtle swim phase.
- **Surface detail:** 9-seed Voronoi shell scute pattern (`scutes`), dome shading, specular highlight, scaly skin mottling, offset soft drop shadows, and animated caustic water ripples.
- **Palettes:** `Twilight`, `Reef`, `Escher`, `Neon`.

---

## Technical Architecture

### 1. Complex Conformal Maps & Seamless Lattice Closure

Every fragment shader transforms screen-space pixel coordinates into a complex coordinate $z \in \mathbb{C}$, applies a holomorphic map $w(z)$, and projects $w$ into lattice coordinates $q \in \mathbb{R}^2$ inside `mapQ(vec2 z)`:

| Mode | Name | Complex Map $w(z)$ | Analytic Jacobian $|w'(z)|$ |
| :--- | :--- | :--- | :--- |
| `0` | Droste spiral | $\log z = \ln\|z\| + i\arg(z)$ | $\dfrac{1}{\|z\|}$ |
| `1` | Double spiral | $\log\!\left(\dfrac{z - a}{z + a}\right)$ | $\dfrac{2a}{\|z - a\|\,\|z + a\|}$ |
| `2` | Quad bloom | $\log\!\left(\dfrac{z^2 - a^2}{z^2 + a^2}\right)$ | $\dfrac{4a^2\|z\|}{\|z-a\|\,\|z+a\|\,\|z-ia\|\,\|z+ia\|}$ |

Because $\log$ is multi-valued with period $2\pi i$ around every zero or pole, a naive tiling would exhibit a visible seam along the branch cut. To close the tiling seamlessly for any integer pair of spiral arms $P$ (`uArms`) and tiles per ring $N$ (`uRings`):

- **Square lattice** (`bloom`, `cosmos`, `sunrise`, `turtles`):
  $$q = \frac{w \cdot (P + iN)}{2\pi i} = \frac{1}{2\pi}\bigl(\operatorname{Re}(w)N + \operatorname{Im}(w)P,\;\operatorname{Im}(w)N - \operatorname{Re}(w)P\bigr)$$
  This maps the $2\pi i$ branch-cut jump onto the integer lattice vector $(P, N) \in \mathbb{Z}^2$.
- **Hexagonal lattice** (`engraving`):
  $$V = P\,e_1 + N\,e_2 = \left(P + \tfrac{1}{2}N,\;\tfrac{\sqrt{3}}{2}N\right), \qquad q = \frac{w \cdot V}{2\pi i}$$

### 2. Period-Invariant Hashing & Parity

- **Consistent tile identity:** Across a branch cut, cell indices shift by $(P, N)$. Each shader computes the invariant key:
  ```glsl
  float key = id.x * uRings - id.y * uArms;
  ```
  Since $(i + P)N - (j + N)P = iN - jP$, every physical tile receives a stable deterministic hash across all branch cuts.
- **Seam-free 2-coloring (`parMode`):** A 2-color checkerboard ($\text{id}_x + \text{id}_y \bmod 2$) closes seamlessly around a pole only when $|P| + N$ is even. When $|P| + N$ is odd, `parMode()` automatically switches to stripes along whichever axis has an even period, preventing parity tears.

### 3. Analytic Anti-Aliasing & Singularity Moiré Suppression

Using GPU finite differences (`fwidth(q)`) across a complex logarithm causes 1-pixel seam artifacts along branch cuts where $\arg(z)$ wraps from $-\pi$ to $\pi$. Instead, `mapQ` computes the **exact analytic Jacobian magnitude** $|\mathrm{d}q/\mathrm{d}z|$:

$$\text{aa} = \left|\frac{\mathrm{d}q}{\mathrm{d}z}\right| \cdot \frac{\text{uPixZ}}{\text{uSS}}$$

This exact per-pixel cell footprint drives:
- **Crisp SDF coverage:** `fill(d, aa) = clamp(0.5 - d / aa, 0.0, 1.0)`
- **Progressive detail attenuation:** Fine interior textures fade out via `detail = 1.0 - smoothstep(0.025, 0.085, aa)` before they can alias.
- **Pole moiré elimination:** As cells shrink below a pixel near singularities, each shader blends smoothly toward the analytic cell-average color (`mix(col, avg, smoothstep(0.12, 0.6, aa))`), with an early return when `aa > 0.6`.
- **Optional 2×2 Supersampling (`uSS`):** Evaluates a rotated/subpixel $2 \times 2$ grid per fragment for ultra-clean edges on high-DPI displays.

### 4. WebGL2 Pipeline & Adaptive Performance

- **Single full-screen triangle:** Vertex buffer `[-1, -1, 3, -1, -1, 3]` renders the viewport in a single `gl.drawArrays(gl.TRIANGLES, 0, 3)` call without diagonal quad overdraw.
- **Adaptive resolution scaling:** Tracks an exponential moving average (`ema`) of frame duration. If `ema > 24 ms` for 45 consecutive frames, `resScale` steps down (floor `0.5`); if `ema < 17.5 ms` for 180 frames, `resScale` recovers toward `1.0` (capped at `devicePixelRatio <= 2`).
- **Premultiplied alpha & vignette:** Renders with `{ antialias: false, alpha: true, premultipliedAlpha: true }` and an optional radial vignette (`smoothstep(1.5, 0.62, length(v))`).
- **Motion accessibility:** Automatically clamps default drift speed when `prefers-reduced-motion: reduce` is active.

---

## Controls & Shortcuts

### Pointer & Touch
- **Drag:** Pan the complex plane (`uCenter`)
- **Mouse wheel / Pinch:** Continuous exponential zoom (`uPixZ`)
- **Double-click:** Reset pan and zoom to origin

### Keyboard Shortcuts
| Key | Action |
| :--- | :--- |
| `←` / `→` | Decrease / increase spiral arms (`-6` to `6`) |
| `↑` / `↓` | Increase / decrease tiles per ring (`3` to `24`) |
| `M` | Cycle conformal map mode |
| `P` | Cycle color palette |
| `Space` | Pause / resume animation |
| `S` | Export current frame as PNG |
| `H` | Toggle UI overlay visibility |

### Embedding & Theme Integration
- **Clean embed mode:** Append `?ui=0` or `?embed=1` to any URL to hide the floating settings button and startup toast.
- **Theme sync:** Respects `window.__THEME__`, `document.documentElement.dataset.theme` (observed live via `MutationObserver`), and `localStorage.getItem('theme')`, with an in-panel `Light/Dark` flip toggle.
- **State persistence:** Each page persists its parameters independently in `localStorage` (`conformal-bloom`, `conformal-cosmos`, `conformal-engraving`, `conformal-sunrise`, `conformal-turtles`).

---

## Running Locally

Open any `.html` file directly in a WebGL2-capable browser, or serve the directory locally:

```bash
python3 -m http.server 8000
```

Then visit:
- `http://localhost:8000/bloom.html`
- `http://localhost:8000/cosmos.html`
- `http://localhost:8000/engraving.html`
- `http://localhost:8000/sunrise.html`
- `http://localhost:8000/turtles.html`
