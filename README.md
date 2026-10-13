# ND Filter Experiment — Final Package

[Project page](https://github.com/bxresil/nd-final)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## Summary
This repo studies **variable ND filters** in the RAW domain.  
We (i) measure transmission vs. nominal stops,  
(ii) quantify color neutrality (ΔE*ab and channel ratios) under **3000K / 6000K**,  
and (iii) provide a fully reproducible pipeline.

**Key findings**
- Transmission falls more slowly than the ideal T = 2⁻ⁿ: the log₂ T fit over ND0–ND5 has slope −0.742 (ideal −1), and ND5 reaches about 3.9 stops instead of 5. The shortfall is concentrated at the lowest settings (`figs/ND_attenuation_screen.png`).
- Color balance shifts warm with density, much more under ~6000 K than ~3000 K: at ND5, R/G rises by 12.9% and B/G falls by 22.8% at 3000 K, versus +58.4% and −55.6% at 6000 K (`data/color_shifts_summary.csv`). The ΔE*ab curves against ND0 include the lightness drop from attenuation, so they are not a pure color-shift measure.
- All figures and CSVs are reproducible via scripts in `code/`.

**Erratum (Berkeley Scientific Journal, Fall 2025).** Table B, the Figure 2 caption and the related discussion swap the R/G and B/G shifts. The data in this repository show R/G increasing and B/G decreasing with density, i.e. a shift toward warmer (redder) tones, not a bluish shift.

## Results (quick view)
<p float="left">
  <img src="figs/ND_attenuation_screen.png" width="44%" />
  <img src="figs/3000K_deLab_vs_n.png" width="27%" />
  <img src="figs/6000K_deLab_vs_n.png" width="27%" />
</p>

---

## Package layout
- `code/` — Python scripts
- `data/` — CSV outputs
- `figs/` — Figures
- `roi/` — ROI overlays

---

## Requirements
- Python 3
- Install with:
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

