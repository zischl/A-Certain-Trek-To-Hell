# A-Certain-Trek-To-Hell

# A-Certain-Trek-To-Hell

Blender..

---

### 01 - Dark Cobble Road with Puddles

|                     Render 1                     |                      Render 2                      |
| :----------------------------------------------: | :------------------------------------------------: |
| ![Render 1](./DarkCobbleRoad/DarkCobbleRoad.png) | ![Render 2](./DarkCobbleRoad/DarkCobbleRoadOV.png) |

- **File:** [`DarkCobbleRoad/DarkCobbleRoad.blend`](./DarkCobbleRoad/DarkCobbleRoad.blend)
- **Focus:**
  - **PBR Material Basics:** UV-mapped color texture darkened through HSV adjustment into Principled BSDF for wet stone albedo.
  - **Bump Mapping:** Dual-stage bump chain layering stone relief with fine procedural noise ripples.
  - **Mask-Driven Shading:** Non-color puddle mask shaped via Color Ramp and Multiply nodes to blend roughness and bump strength between stone and water.
  - **Image-Based Lighting:** HDRI world environment driving reflections across wet stone and puddles.

---

### 02 - Moonlit Torii Lake

|           Render 1           |              Render 2               |
| :--------------------------: | :---------------------------------: |
| ![Render 1](./Lake/Lake.png) | ![Render 2](./Lake/LakeCloseUp.png) |

- **File:** [`Lake/Lake.blend`](./Lake/Lake.blend)
- **Focus:**
  - **Curved Backdrop & Emission Shading:** A 64 KB night sky and mountain mapped on as bg.
  - **Procedural Water Ripples:** Anisotropic horizontal wave breakup driven by a Noise Texture stretched via Texture Coordinate Mapping into a Bump node.
  - **Grazing-Angle Reflections:** Dark indigo screen-space reflections.

---
