# FEFCO Corrugated Box & Dieline Specification Reference

Open reference dataset of standard **FEFCO** corrugated box codes (`0201`, `0203`, `0421`, `0427`, `0713`), corrugated flute board calipers (`E`, `B`, `C`, `EB`, `BC`), bend/crease allowances, and blank sheet formulas for CAD dieline engineers and laser/plotter operators.

## Corrugated Flute Thickness & Bend Allowance Reference

| Flute | Nominal Caliper (`t`) | Typical Crease Allowance | Primary Packaging Use |
|---|---:|---:|---|
| **E-Flute** | `1.5 mm` | `1.5 mm` | Retail cartons & flat mailers |
| **B-Flute** | `3.0 mm` | `3.0 mm` | Die-cut mailers & inner boxes |
| **C-Flute** | `4.0 mm` | `4.0 mm` | Standard FEFCO 0201 shipping cartons |
| **EB-Flute** | `4.5 mm` | `4.5 mm` | Double-wall e-commerce protective boxes |
| **BC-Flute** | `7.0 mm` | `7.0 mm` | Heavy industrial & export pallets |

## CAD Layer Convention (DXF / SVG)
- `CUT` (Red `#DC2626`, continuous line): External perimeter & slots.
- `CREASE` (Green `#16A34A`, dashed line): Fold and score lines.
- `BLEED` (Cyan `#0284C7`, dotted line): Artwork print bleed offset (`+3 mm`).

## Interactive Parametric DXF / SVG / 1:1 PDF Generator
Generate parametric FEFCO dielines with live flute compensation and export directly to layered `DXF`, `SVG`, or 1:1 calibrated `PDF` locally in your browser via **[BoxDXF](https://boxdxf.com)** (no registration or server upload).

## Files
- [`fefco-styles-flutes.json`](./fefco-styles-flutes.json) — Machine-readable FEFCO style formulas & flute thickness specs.
- [`LICENSE`](./LICENSE) — MIT License.
