# UE 5.8 Performance, Nanite, Lumen & Optimization

## 1. Nanite Geometry & Materials in UE 5.8
- **Nanite Programmable Rasterizer & Compute**:
  - Nanite natively handles high polygon counts, reducing traditional LOD authoring.
  - Enable Nanite on Static Meshes via Asset Details or Bulk Matrix Editor.
  - In UE 5.8, ensure materials with Masked blend modes or World Position Offset (WPO) are evaluated with Nanite material compute passes for optimal draw-call collapsing.
- **Nanite Metrics**:
  - `r.Nanite 1` (Toggle Nanite)
  - `r.Nanite.ViewFilter 1` (Inspect Nanite cluster rasterization modes)

## 2. Lumen Global Illumination & Reflections
- **Hardware Ray Tracing (HWRT) vs Software Ray Tracing (SWRT)**:
  - SWRT uses Global Distance Fields and Mesh Distance Fields.
  - HWRT leverages GPU ray tracing pipeline for high-detail geometry and skinned meshes.
- **Key Lumen Console Commands**:
  - `r.Lumen.DiffuseIndirect.Allow 1`
  - `r.Lumen.Reflections.Allow 1`
  - `r.Lumen.Visualize 1` (Visualize Lumen Scene surface cache / cards)

## 3. Profiling Tools & Workflows

### 3.1 Unreal Insights
1. Launch game/editor with `-trace=cpu,gpu,frame,bookmark,loadtime`.
2. Open `UnrealInsights.exe` from `Engine/Binaries/Win64/`.
3. Analyze Timing View for frame spikes, CPU thread bottlenecks (`GameThread`, `RenderThread`, `RHIThread`), and asset load stalls.

### 3.2 In-Engine Stat Commands
- `stat fps` / `stat unit`: Check overall frametime vs Game, Render, and RHI bottlenecks.
- `stat rhi`: GPU memory and draw calls.
- `stat game`: GameThread tick performance breakdown.
- `stat memory`: RAM / VRAM allocation breakdown.
- `stat scenerendering`: Scene rendering pass cost.

### 3.3 PSO (Pipeline State Object) Caching
- Prevent runtime hitching by recording and pre-compiling PSOs before packaging shipping builds.
