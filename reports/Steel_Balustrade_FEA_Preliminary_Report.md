# Steel balustrade post and concrete anchorage

Reza Babapiri · 13 December 2026 · Revision 00 · ANSYS Mechanical 2025 R2 Student

**Preliminary numerical investigation. Independent training model; not an EMT product certification, physical test report or construction approval.** This is a web-text adaptation of the four-page author report.

## 1. Scope and model
Single SHS 50 × 50 × 3 mm steel post, base plate, four M12 anchors with washers and nuts, and a C30/37 concrete edge beam. One load case; large deflection and nonlinear contacts. Not the entire balustrade system.

| Component | Material / modelling assumption |
|---|---|
| Post and base plate | S275; E = 210,000 MPa, ν = 0.30; ideal elastic–perfectly plastic, yield = 275 MPa |
| Anchors, nuts, washers | Steel class 8.8; elastic, no verified product-specific resistance |
| Concrete | C30/37; E = 33,000 MPa, ν = 0.20; linear elastic, no cracking or crushing law |
| Interfaces | Bonded post–plate and idealized anchor–concrete interfaces; frictional plate–concrete and other contacts |

Solver input review recorded material 13 for post and plate and 15 for concrete. Plasticity revision: `TB,PLAS,13,1,,BISO`; `TBDATA,1,275,0`; plastic strain output `OUTRES,EPPL,ALL`. The latest ERESX run was documented by screenshots, not a separately supplied solver deck.

## 2. Numerical verification and steel results
Initial contact/constraint issues produced approximately 7,383 mm displacement; the failed solution was discarded after correction. Material refresh was needed to transfer plasticity into the solver input.

| Local mesh (mm) | Max displacement (mm) | Post unaveraged extrapolated von Mises (MPa) |
|---:|---:|---:|
| 15 | 7.4738 | 300.82 |
| 12 | 7.4782 | 345.69 |
| 8 | 7.4756 | 361.28 |

Between 12 and 8 mm, displacement changed by 0.035% and peak stress increased by 4.51%. Global mesh also changed (30 to 40 mm); this is sensitivity evidence, not controlled convergence. Student licence constrained refinement. Final input records 40,511 solid elements and 54,220 contact elements.

| Quantity | Value |
|---|---|
| Maximum displacement | 7.4756 mm; serviceability limit not checked |
| Support force | 824.13 N; Y ≈ −824.13 N |
| Support moment | 1.1494 kN·m at reported support reference |
| Post von Mises, unaveraged | 191.66 MPa with ERESX,NO; 361.28 MPa with extrapolation |
| Post plastic strain | 0 mm/mm reported |
| Base plate von Mises | 68.275 MPa averaged; unaveraged check pending |
| Anchor stress results 3–6 | 107.37 / 121.87 / 0.33245 / 0.38563 MPa unaveraged; body ID mapping pending |

ERESX,NO copies integration-point results to nodes instead of extrapolating [1]. Reported peak fell 46.95%, while displacement and reaction remained unchanged. This is a reporting change, not physical stress reduction. The nominal yield-to-reported-stress ratio 275/191.66 = 1.435 is not a design safety factor. Local surface stress and weld behaviour remain unresolved.

## 3. Concrete and contact assessment

| Quantity | Reported value |
|---|---|
| Concrete maximum principal stress | 42.126 MPa unaveraged; 26.563 MPa averaged |
| Concrete minimum principal stress | −4.393 MPa averaged |
| Path 3 / axial-like (120 mm) | Peak 3.9185 MPa; above 2.9 MPa from approximately 8.06 to 27.28 mm |
| Path 4 / transverse-like (76.609 mm) | Peak 9.0114 MPa; below approximately 2.9 MPa at approximately 19 mm |
| Global contact pressure | −62.796 to +74.03 MPa averaged |
| Global contact penetration | 0.0025996 mm maximum averaged |

The 42.126 MPa peak occurs at the rim of a loaded anchor hole. Reference mean tensile strength is approximately 2.9 MPa. Linear-elastic stresses suggest possible local cracking or contact idealization effects, not crack size or anchor failure. Path 4 contains missing initial samples; distances are from the path origin, not verified hole-edge distances.

## 4. Industrial workflow and release criteria

1. Confirm use, geometry, material, load combinations, acceptance criteria and applicable standards; distinguish design verification, type testing and production inspection.
2. Check bending, shear, deflection, welds, plate and anchor-group demand with validated calculations or manufacturer anchor design tools.
3. Start with a simple beam/shell or linear solid FEA if appropriate; verify supports, load path, reactions and mesh sensitivity. Escalate nonlinear contact as needed.
4. Where required, perform representative physical load/function tests under an approved procedure; record load, displacement, residual deformation, damage and acceptance. Routine production checks include dimensions, weld/finish and function.
5. Document calculations, drawings, material/anchor data, test evidence and independent review as required.

**Open items:** applicable project loads and ULS/SLS criteria; actual anchor type, embedment, edge distance, spacing, interface, preload and ETA data; individual axial/shear forces and combined steel, pull-out, concrete cone, splitting, edge and pry-out checks as applicable; post, plate and weld capacity; local mesh and serviceability; cracked concrete and reinforcement; solver warning review and qualified approval. No compliance check has been completed.

References (framework only, not certification):
- [1] ANSYS Mechanical APDL 2025 R2, Basic Analysis Guide §3.6: https://ansyshelp.ansys.com/public/Views/Secured/corp/v252/en/ans_bas/Hlp_G_BAS2_7.html
- [2] UNI EN 1992-4:2018, Design of fastenings for use in concrete. Verify applicable edition and product ETA: https://store.uni.com/uni-en-1992-4-2018
- [3] Italian D.M. 17 January 2018 (NTC), as applicable and amended: https://www.gazzettaufficiale.it/eli/id/2018/2/20/18A00716/sg
- [4] EN 14351-1:2006+A2:2016 for windows and external pedestrian doorsets, where applicable to separate product scope.

**Conclusion:** retain as a documented training benchmark. Steel results are preliminary; concrete tensile hotspots and anchorage resistance are unresolved. No physical tests, product pass/fail, safety approval or employer procedure are claimed.
