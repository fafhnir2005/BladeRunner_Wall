# Generative Light Wall (Interactive LED Panel Wall)

A full-screen, interactive **HTML5 Canvas light wall** in a retro-neon style. It simulates a freely scalable grid of glowing LED/neon panels with dynamically breathing segments, neighbor interaction, flash-merge effects, and a true multi-pass bloom/glow – all contained in a single, dependency-free HTML file.

---

## Features

* **Variable Grid up to 32 × 32:** Independently configure width (2–32 panels) and height (1–32 panels).
* **Dynamic Segment Heights (Zero-Sum):** Each column consists of 10–14 segments that organically expand, compress, and displace their neighbors.
* **Neighbor Interaction:** Bright or pulsing segments transfer energy to their direct neighbors above and below, as well as gently to adjacent columns.
* **High Contrast & Black Gaps:** Deliberately placed dark pauses and variable spacing ensure deep blacks and intense vibrancy.
* **Flash-Merge Effect:** Occasionally, two adjacent active bars briefly merge into a single element with a bright flash of light.
* **Multi-Pass Bloom/Glow:** Performant offscreen rendering using three soft blur passes and additive blending.
* **3 Vibrant Color Palettes:**
  * *Warm / Retro-Neon* (Red, Orange, Golden Yellow with Magenta/Cyan accents)
  * *Cool / Cyberpunk* (Cyan, Electric Blue, Violet, Hot Pink, Mint)
  * *Monochrome Amber* (Copper to incandescent gold)
* **Distraction-Free Fullscreen:** The semi-transparent control bar only appears on mouse movement, touch, or when clicking the gear icon.

---

## Live Demo & Local Usage

1. Download the `lichtwand.html` (or `index.html`) file.
2. Open it directly by double-clicking in any modern browser – **no build step** and **no web server** required.

### Hosting with GitHub Pages

1. Rename `lichtwand.html` to `index.html`.
2. In your repository, go to **Settings → Pages**.
3. Under *Build and deployment*, select the `main` branch and click **Save**.
4. After about a minute, your light wall will be live at `https://<your-username>.github.io/<repository-name>/`.

---

## Controls

Move your mouse or tap the screen to reveal the control bar:

| Control | Function |
| :--- | :--- |
| **Play / Pause** | Pause or resume the animation |
| **Speed** (*Tempo*) | Speed of transitions and wave motion (`0.1×` to `3.0×`) |
| **Dynamics** (*Atmung*) | Intensity of the displacing height dynamics (`0.0` to `1.8`) |
| **Glow** | Intensity of the multi-pass neon bloom (`0.0` to `2.8`) |
| **Grid** (*Raster*) | Independent selection for width × height (up to `32 × 32`) |
| **Colors** (*Farben*) | Smooth transition between the three color palettes |
| **Fullscreen** | Toggle frameless fullscreen mode |

---

## Technologies

* HTML5 Canvas 2D API (with offscreen canvas for the bloom pass)
* Vanilla JavaScript (zero-sum layout, sine waves, energy coupling)
* Tailwind CSS (via CDN for the minimal control bar)

---

## License

This project is open for free use and modification (e.g., under the GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007)).
