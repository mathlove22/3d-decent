# 🏔️ 3D Gradient Descent Visualizer

An interactive 3D visualization of **gradient descent** built with Three.js — see exactly how an optimizer navigates a loss landscape, why momentum matters, and how local minima trap vanilla gradient descent.

**🚀 Live demo: https://mathlove22.github.io/3d-decent/**

![screenshot placeholder](docs/screenshot.png)

## ✨ Features

- **Real 2D → height surface** rendered as a textured 3D mesh with vertex‑color heatmap and contour wireframe overlay.
- **Three loss landscapes:**
  - **Bowl** — `f(x,y) = x² + y²` (the friendly convex case)
  - **Valley** — `f(x,y) = 0.5x² + 3y²` (anisotropic, shows zig‑zag without momentum)
  - **Hilly** — `f(x,y) = 0.08(x² + y²) + sin(1.4x)cos(1.4y)` (multi‑modal, demonstrates local‑minimum traps)
- **Momentum gradient descent** with adjustable `β` (Polyak momentum).
- **Live gradient arrow** showing the actual next‑step direction along the surface tangent.
- **Trail** of past positions, **iteration counter**, **loss / position / gradient readout**.
- **Speed in real steps/second** — finally a sensible unit.
- **Keyboard shortcuts**: `Space` start/pause, `R` reset, `1/2/3` switch function.
- Auto‑reset when sliders are nudged at a converged point (so changing momentum mid‑run actually re‑runs).

## 🧪 Try this

1. Pick the **Hilly** function.
2. Run with momentum **0** — it will get stuck in a local minimum (`f ≈ −0.53`).
3. Reset, raise momentum to **0.9** — it punches through the saddle and reaches the global minimum (`f ≈ −0.91`).

That single experiment captures why every modern optimizer (SGD+momentum, Adam, Lion, ...) inherited this idea.

## 🧠 Math behind it

For a smooth scalar function `L : ℝⁿ → ℝ`, the directional derivative along unit vector **u** is

```
∂L/∂u = ∇L · u = ‖∇L‖ cos θ
```

This is minimized at `θ = 180°`, i.e. **u = −∇L / ‖∇L‖** — the direction of steepest descent. Gradient descent simply takes a step proportional to that direction:

```
w ← w − α ∇L(w)
```

Momentum keeps an exponentially decaying memory of past velocities, which cancels orthogonal zig‑zag and accumulates motion along consistent directions:

```
v ← β v − α ∇L(w)
w ← w + v
```

`β = 0.9` is the conventional choice and matches the default in PyTorch's `optim.SGD(momentum=0.9)`.

## 🛠️ Running locally

Everything is a single static HTML file — no build step.

```bash
git clone https://github.com/mathlove22/3d-decent.git
cd 3d-decent
python3 -m http.server 8000
# open http://localhost:8000
```

Three.js is loaded from a CDN via an importmap, so you need an internet connection on first load.

## 📂 Project structure

```
3d-decent/
├── index.html      # the whole app
├── README.md
└── LICENSE
```

## 📄 License

MIT — see [LICENSE](LICENSE).

## 🙌 Credits

Built as an interactive companion to learning about optimization in machine learning. Three.js by [mrdoob](https://github.com/mrdoob/three.js/) and contributors.
