---
name: reverse-engineer-stl-to-openscad
description: "Reverse-engineer an unknown binary STL into a parametric OpenSCAD model. Use when asked to \"replicate\", \"rebuild\", \"parametrize\", or \"recreate\" an STL so its dimensions become tunable. Covers mesh analysis, mandatory visualization from multiple angles, shape inference, and rendering a print-ready manifold replacement."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-06T23:04:25.785Z
  updated: 2026-12-06T23:09:37.595Z
  sessions:
    - 01a24d96-a580-746e-b164-2e7b0ec6c905
  projects:
    - /tmp
---

# Reverse-engineer an STL into a parametric OpenSCAD model

Use when given a binary STL and asked to "replicate", "rebuild", "parametrize", or "recreate" it so dimensions become tunable.

## Workflow

### 1. Characterize the source STL (no external mesh libs needed)

```python
import struct
from collections import defaultdict

with open(path, "rb") as f:
    f.read(84)  # 80-byte header + uint32 tri count
    tris = []
    while True:
        d = f.read(50)
        if len(d) < 50: break
        vs = [struct.unpack("<fff", d[o:o+12]) for o in (12, 24, 36)]
        tris.append(vs)
```

From `tris` extract:
- **Triangle count** and **header string** (reveals origin: `STLB ATF` = Autodesk, `SolidWorks`, etc.)
- **Bounding box** (min/max over all verts per axis)
- **Z-band profile**: bucket triangles by average Z, report (x_range, y_range, count) per 5mm band — this reveals structure (flat base vs raised walls vs protrusions) without any visualization

### 2. VISUALIZE the original from multiple angles — CRITICAL

**Do NOT skip this step.** Z-band slicing is a good start but it cannot capture complex 3D shapes (hollow trays, internal dividers, organic curves, etc.). Render the original STL via OpenSCAD `import()`:

```bash
cat > /tmp/show.stad <<'EOF'
import("/path/to/original.stl");
EOF
openscad -o view1.png --viewall --camera=20,105,20,55,0,325,500 /tmp/show.stad
openscad -o top.png --viewall --camera=20,105,20,0,0,0,500 /tmp/show.stad
openscad -o side.png --viewall --camera=20,105,20,90,0,0,500 /tmp/show.stad
```

Also render ASCII-art cross-sections (1mm Z-bands, X-Y grids) and plan views (top-down at multiple Z heights) to understand internal structure:

```python
# Cross-section at Y=N: which X-Z cells have material?
# Plan view at Z=N: which X-Y cells have material?
```

**The user will compare your rebuild visually against the original.** If you skip visualization, your rebuild will be wrong and the user will say "it doesn't look like the one I gave you at all."

### 3. Infer the shape vocabulary from the band profile + visualizations

Look for:
- A **low-Z band with full X/Y span** → base plate or floor
- **Hollow interior** (walls at edges, empty middle at mid-Z) → tray/bin
- **Vertical walls at mid-height that appear in multiple Y slices** → internal dividers running along Y
- **Disjoint Y ranges at different Z** → L-shape, cantilever, clip lip
- **Small high-Z pockets** → bosses, standoffs, clip hooks

Name each inferred feature; these become your OpenSCAD modules.

### 4. Ask the user what "replicate" means

Offer concrete options (parametric rebuild / resize / modify / just print / find similar). Only parametric rebuild needs the rest of this workflow. Ask what it mounts to / what goes in it — defaults can be guessed from the STL but context improves the design.

### 5. Write the parametric .scad

Structure:
- **Parameters block at top** — every dimension that might change, with comments and sensible defaults matching the source STL's bounding box
- **One module per inferred feature** (`base_plate()`, `riser()`, `clip_lip()`, …)
- **Boolean ops via `difference()`** for slots, holes, relief cuts
- **`hull()` + `translate()`** for organic transitions (tilted walls, gussets)

Use `$fn = 48` or `64` for print-quality curves. Keep the union at the end as `base(); riser();` etc.

### 6. Render both preview and print STL in one call

```bash
openscad -o preview.png --viewall --colorscheme Tomorrow \
    --camera=0,0,Z,55,0,325,D preview.scad
openscad -o output.stl input.scad
```

Choose camera Z and distance D from the bounding box (Z = mid-height, D = ~2× longest dimension). Verify the STL output says `manifold: Status: NoError` and `Genus: 0` — non-manifold means a boolean failed and the print will be rejected by slicers.

### 7. Show side-by-side comparison

Render your rebuild from the **same camera angles** as the original (perspective, top, side, 45°). Show them inline so the user can compare visually:

```
Original → [img]  Rebuilt → [img]
```

List what's matched and ask what's still off. Provide the parameter block as a code snippet so the user sees what's tunable.

### 8. Report back with

- Preview images inline (side-by-side comparison)
- Table of output files with purpose
- The parameter block as a code snippet
- Print-orientation advice specific to the shape (which way up, supports needed or not, brim, infill)

## Key insight

Z-band slicing turns any opaque mesh into a readable shape description in 20 lines of Python — but **visualization is mandatory**. Render the original from multiple angles (perspective, top, side, cross-sections) BEFORE building. The user will compare visually, and if your rebuild doesn't look like the original, they'll reject it. Show side-by-side comparisons so they can validate incrementally.
