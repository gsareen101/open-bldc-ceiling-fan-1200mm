# Open-Source 1200 mm Twisted-Airfoil BLDC Ceiling Fan Blade

[[https://img.shields.io/badge/License-CERN--OHL--P--2.0-blue.svg]](https://cern-ohl.web.cern.ch/)
[[https://img.shields.io/badge/Status-Analytical%20Concept-orange.svg]](#disclaimer)

An open-source, royalty-free parametric 3D CAD concept for a **1200 mm (48-inch) 3-blade twisted cambered airfoil ceiling fan** designed for standard 28–30 W Indian BLDC motor hubs.

Published publicly and free of cost for any manufacturer, MSME, engineer, or student to evaluate, prototype, modify, and manufacture without licensing fees.

## Analytical Design Targets (Requires Physical Lab Validation)

| Parameter | Design Target | Notes |
| :--- | :--- | :--- |
| **Sweep Diameter** | 1200 mm (3 blades) | Standard Indian domestic ceiling fan size |
| **Airfoil Profile** | Modified NACA 4412 | 24° root pitch → 9° tip pitch, 3.2 mm rounded trailing edge |
| **Tip Geometry** | 35 mm upturned winglet | Reduces tip-vortex losses and aerodynamic noise |
| **Target Material** | ABS-GF15 or PC-ABS | Recommended for stiffness and creep resistance |
| **Motor Operating Point** | 28–30 W BLDC @ ~330 RPM | Fits standard Indian 1200 mm BLDC motor hubs |
| **Projected Air Delivery** | ~245–255 CMM | Analytical BEMT estimate (untested) |
| **Projected Service Value** | ~8.3–8.9 CMM/W | Targets BEE 2026–2028 5-Star (≥ 6.5 CMM/W under IS 374:2019) |
| **Est. Ex-Factory BOM** | ₹1,350–₹1,730 / unit | Indicative estimate for 500–1,000 unit batches |
| **Est. Blade Mold Tooling** | ₹1.7–₹2.2 lakh | Indicative P20 steel injection mold estimate |

## Repository Contents

- `cad/blade_1200mm_v1_mold.scad` — Parametric single-piece blade geometry intended as a starting point for STEP/IGES surfacing and injection mold design.
- `cad/blade_1200mm_v2_printable.scad` — Prototype version split into two interlocking dovetail halves with dual internal carbon-fiber spar channels for desktop 3D printing and bench testing.

## How to Generate STL / 3MF Files

1. Install [OpenSCAD](https://openscad.org/) (free, open-source).
2. Open either `.scad` file in `cad/`.
3. Adjust hub bolt-hole spacing, blade root thickness, or winglet height in the parameter block at the top of the script to match your specific BLDC motor hub.
4. Press **F6** (Render) and export as **STL** or **3MF**.

## Required Validation Before Commercial Production (India)

Any manufacturer adapting this geometry must independently complete:

1. **Structural FEA & Creep Testing** for the chosen polymer grade (ABS-GF15 / PC-ABS) at maximum RPM and 45 °C+ ambient Indian summer temperatures.
2. **Dynamic Balancing** to ISO 21940-11 (Grade G6.3 or tighter) across matched 3-blade sets.
3. **BIS & BEE Certification** via a NABL/BIS-accredited lab per **IS 374:2019** (and electrical safety under **IS 302-2-80**) before claiming ISI compliance or BEE star ratings.
4. **Freedom-to-Operate (FTO) Check** against active Indian Industrial Design Registrations and patents.

## License

This design is released under the **CERN Open Hardware Licence Version 2 - Permissive (`CERN-OHL-P-2.0`)**. See the `LICENSE` file for full terms.

## Disclaimer

This repository is provided strictly **"AS-IS" for conceptual and educational reference only**, without warranty of any kind—express or implied—including safety, structural integrity, merchantability, fitness for a particular purpose, or non-infringement. All airflow, wattage, cost, and BEE star-rating figures are theoretical analytical targets and have **not** been lab-certified. Any party prototyping, molding, or selling products based on these files assumes sole legal, safety, regulatory, and IP responsibility.
