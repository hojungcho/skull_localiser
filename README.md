# navigator-drawings

**Parametric engineering drawings for the Navigator — a 16-camera umbrella-dome head scanner for EEG/EBG electrode digitization.**

Pure-Python, zero-CAD. Every sheet is generated from one parameter file, so changing a single number (e.g. the dome radius after you measure the real frame) regenerates all four A3 drawings, the camera coordinate table, and nine clean illustration figures for slides.

<p align="center">
  <img src="NAV-001_elevation.png" width="48%"> <img src="NAV-002_plan.png" width="48%">
</p>

---

## What the device is

Navigator is a photogrammetry rig for locating EEG and EBG (electrobulbogram) electrodes on a subject's head without an MRI or a Polhemus digitizer. Sixteen Raspberry Pi 3A+ + Arducam IMX519 (16 MP) camera modules are clamped to the ribs of an umbrella-shaped aluminum dome (R ≈ 450 mm) and fire simultaneously over UDP. The 16 photos are reconstructed into a 3D head mesh (Meshroom), the electrode positions are extracted, and the mesh is warped onto the MNI152 template to build a subject-specific head model for DICS/LCMV beamforming.

The subject enters from the front by ducking under the rim and sitting up inside the dome. A central square post runs from the apex hub down to a height-adjustable base, so the head sits 150 mm forward of the dome axis. LED strips on the rib flanks fire *outward* at the fabric shell, which acts as a large diffuse reflector — indirect bounce lighting with no shadows or specular hot-spots on the electrodes.

---

## Drawing set

| Sheet | File | Content |
|---|---|---|
| NAV-001 | `sheet1.py` → `NAV-001_elevation.*` | Front & right-side elevations (1:6). Dome, ribs, post, sleeve, base, subject entry path |
| NAV-002 | `sheet2.py` → `NAV-002_plan.*` | Plan view with camera balloons, **Table 1: camera XYZ / tilt / distance-to-head**, **Table 2: parts list** |
| NAV-003 | `sheet3.py` → `NAV-003_lighting.*` | Section A–A with bounce-light ray trace, rib cross-section with LED wedge (2:1), lens hood (1:1), LED wiring, lighting spec |
| NAV-004 | `sheet4.py` → `NAV-004_bracket.*` | Camera bracket plate for Pi 3A+ + IMX519 (1:1), rib-clamp assembly section, tilt-wedge principle, bracket BOM |

All four sheets are A3 landscape, third-angle projection, with zone grid, title block, general notes and Korean/English dual labels. `NAV_Drawings_A3.pdf` bundles them.

`make_figs.py` renders the same geometry in **illustration mode** — no dimensions, numbers, tables or title block — and auto-crops each view to a tight PNG for presentations:

```
figs/01_front_elevation.png     figs/04_section_lighting.png    figs/07_bracket_plate.png
figs/02_side_elevation.png      figs/05_rib_detail.png          figs/08_bracket_assembly.png
figs/03_plan_camera_layout.png  figs/06_lens_hood_detail.png    figs/09_tilt_principle.png
```

---

## Repository layout

```
.
├── params.py          # ← the only file you normally edit: dome geometry + camera layout
├── dwg.py             # tiny SVG drafting library (Sheet class) — lines, arcs, dims, leaders, hatching, title block
├── sheet1.py          # NAV-001
├── sheet2.py          # NAV-002
├── sheet3.py          # NAV-003
├── sheet4.py          # NAV-004
├── make_figs.py       # illustration-mode figure exporter
├── BioRender_prompts.md   # text prompts for 3D renders of the same device
├── NAV-00*.svg / .png     # generated sheets (committed for convenience)
├── NAV_Drawings_A3.pdf
└── figs/                  # generated illustration PNG/SVG
```

### `params.py`

```python
R        = 450.0    # dome radius to rib centreline            [VERIFY]
N_RIB    = 16       # ribs, 22.5° apart                        [VERIFY]
RIB_W, RIB_T = 20.0, 3.0   # flat-bar section                 [VERIFY]
POST     = 40.0     # square post                              [VERIFY]
BASE     = 400.0    # base plate                               [VERIFY]
H_RIM    = 1150.0   # rim height above floor (adj. 1050–1300)
HEAD_Y, HEAD_Z = 150.0, 100.0   # head centre: forward of axis, above rim
CAMS = [(id, azimuth°, elevation°, group), ...]   # 16 entries
```

Items marked `[VERIFY]` are nominal values estimated from the as-built frame and must be replaced with tape-measure values. `xyz(az, el)` converts a camera's spherical position on the dome to Cartesian coordinates; every sheet and the coordinate table derive from it.

### `dwg.py`

A ~380-line drafting helper that writes SVG directly (no external CAD or matplotlib). The `Sheet` class provides:

- line types: visible / thin / hidden / centre / dimension / leader
- `dim_h`, `dim_v`, `dim_r`, `angle_dim` — dimension lines with arrowheads
- `leader`, `balloon` — callouts and part/camera balloons
- `hatch_rect`, `hatch_circle` — section hatching via clipPath
- `camera` — symbolic camera glyph oriented toward a target
- `frame`, `title_block`, `notes`, `table`, `view_title` — A3 sheet furniture
- `CLEAN` flag — when `True`, suppresses every dimension, number-bearing label, table and the title block, leaving a clean illustration; `clean_text()` strips numeric tokens from remaining labels

Coordinates are in pixels at 4 px per paper-mm (A3 = 1680 × 1188). Each sheet sets its own object scale (e.g. `S = 4/6` for 1:6).

---

## Requirements

```
python >= 3.10
cairosvg
pillow
```

A CJK-capable font must be installed for the Korean labels — the sheets reference **Noto Sans CJK KR** (falls back to `Noto Sans KR, sans-serif`). On Debian/Ubuntu:

```bash
sudo apt install fonts-noto-cjk
pip install cairosvg pillow
```

---

## Usage

Regenerate the four sheets (SVG + 2× PNG each):

```bash
python sheet1.py && python sheet2.py && python sheet3.py && python sheet4.py
```

Regenerate the illustration figures:

```bash
python make_figs.py
```

Bundle to PDF:

```bash
python - <<'EOF'
from PIL import Image
pages = [Image.open(f"NAV-00{i}_{n}.png").convert("RGB")
         for i, n in zip((1,2,3,4), ("elevation","plan","lighting","bracket"))]
pages[0].save("NAV_Drawings_A3.pdf", save_all=True, append_images=pages[1:], resolution=203)
EOF
```

### Typical workflow after measuring the real frame

1. Measure rim diameter, rib section, post and base plate. Edit `params.py`.
2. Run the four `sheet*.py` scripts — Table 1 (camera coordinates and tilt angles) updates automatically.
3. Set each bracket's tilt wedge from Table 1, align with a laser pointer to the head marker `H`, tighten.
4. Run `make_figs.py` for slide figures.

---

## Design notes captured in the sheets

- **Camera layout**: 5 low (el 15°) + 6 mid (45°) + 4 high (65°) + 1 crown (78°), staggered by one rib so no azimuth gap. The rear rib (180°) carries no camera because the post sits behind it.
- **Head position**: offset 150 mm forward of the post, 100 mm above the rim. All optical axes converge on this point; Table 1 lists the required tilt per camera.
- **Lighting**: COB LED 5000–5500 K on both flanks of each rib, aimed outward through 30° 3D-printed wedges. Fabric interior should be white (add a liner if the shell is tinted). Lens hoods block direct side-light; no diffuser cut-outs needed.
- **Bracket**: 2 mm Al plate, 80 × 110, holds Pi 3A+ (component side toward subject) and IMX519 on the back face with the lens through a ø12 hole; 3D-printed C-clamp grips the 20 × 3 rib flat bar without drilling.
- **Entry**: no front opening in the ring — the subject ducks under the rim. No front brace.

---

## Related

- Pipeline downstream of these photos: Meshroom → `mesh2mni` (MATLAB/FieldTrip) → `ft_sourceanalysis` (DICS).
- Homölle & Oostenveld (2019), *J. Neurosci. Methods* 326:108378 — 3D-scanner electrode digitizing that this rig is designed to reproduce without a structured-light scanner.
- Iravani et al. (2020), *Nat. Commun.* 11:648 — non-invasive EBG recording (the four nasal-bridge electrodes the front camera is positioned for).

## License

MIT (drawings and code). Hardware is a research prototype — verify all `[VERIFY]` dimensions before fabrication.

## Author

J. Ha — Olfacto Lab, Hanyang University
