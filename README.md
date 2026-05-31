# Gaussian Splatting — demo web

Visor de un modelo 3D **Gaussian Splatting** capturado con una Insta360 X3 y entrenado
en local (AMD, vía Vulkan/[Brush](https://github.com/ArthurBrussee/brush)).

- **Visor:** [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) (Three.js), cargado por CDN.
- **Modelo:** `model.splat` (~28 MB, formato antimatter15: posición + escala + color base + rotación, sin SH de orden alto).
- **Controles:** arrastrar = orbitar · scroll = zoom · click derecho = desplazar.

Página estática: `index.html` + `model.splat`. Publicado con GitHub Pages.

Generado con el pipeline en `~/Projects/gsplat` (stitch X3 → COLMAP → Brush → `ply_to_splat.py`).
