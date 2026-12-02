# Laminar Pipe Flow — CFD Verification

Reza Babapiri | December 2026 | Self-directed educational study | ANSYS Fluent 2025 R2 Student

## Objective and model
Verify steady incompressible, axisymmetric laminar flow using an analytical benchmark and spatial refinement. L = 2 m; D = 0.02 m; R = 0.01 m; U = 0.05 m/s; rho = 998.2 kg/m³; mu = 0.001003 Pa s. Uniform inlet velocity; pressure outlet 0 Pa gauge; no-slip wall. SIMPLE; second-order pressure and momentum; residual targets 1e-6. Structured 200×10, 400×20 and 800×40 grids. Re = rho U D / mu = 995.21.

## Analytical references
Fully developed axial speed u(r) = 2U[1 − (r/R)^2]; u_max = 0.1 m/s. |dp/dx| = 32 mu U / D² = 4.012 Pa/m. Darcy f = 64/Re = 0.064308. Fully developed pressure drop over 2 m = 8.024 Pa; actual developing-flow pressure drop is higher. Analytical mass flow = rho U pi R² = 0.01567969 kg/s.

## Numerical results
| Cells | Area-weighted pressure drop (Pa) | Peak velocity (m/s) | Developed gradient magnitude (Pa/m) | Entrance length (m) |
|---:|---:|---:|---:|---:|
| 2,000 | 9.4557225 | 0.09894776 | 3.98880 | Not reached |
| 8,000 | 9.5636321 | 0.09969319 | 4.01771 | 1.19992 |
| 32,000 | 9.6118596 | 0.09988156 | 4.02527 | 1.13368 |

Centerline gradient: least-squares fit over x = 1.3–1.9 m; fine R² ≈ 0.9999991. Fine maximum velocity error 0.11844%, pressure gradient and Darcy friction factor error 0.331%. Fine f = 0.064520. Inlet mass flux +0.015679688934 kg/s, outlet −0.015679688950 kg/s, net −1.58539e−11 kg/s. Relative imbalance 1.01e−7%. Archived final monitor indices: coarse 143, medium 684 (includes previous iterations), fine 821. These are not comparable CPU timings.

## Radial velocity at x = 1.5 m
| Metric | Medium (21 points) | Fine (41 points) |
|---|---:|---:|
| Relative discrete L2 (%) | 0.417729 | 0.245919 |
| MAE (m/s) | 0.000234643 | 0.000129520 |
| RMSE (m/s) | 0.000304612 | 0.000179457 |
| Maximum absolute error (m/s) | 0.0005352 | 0.0003491 |

Relative L2 = norm(u_CFD − u_analytical)/norm(u_analytical); each grid evaluated at its own sample points, so comparisons are discrete and not a continuum error norm. The station may retain small developing-flow effects.

## Grid convergence
Refinement ratio r=2 in both directions. For monotonically converging quantities, observed order p = ln(abs((C−M)/(M−F)))/ln(r). Fine-grid GCI = 1.25 abs(F−M)/abs(F)/(r^p−1), expressed in percent.
| Quantity | Observed p | Extrapolated | Fine GCI (%) |
|---|---:|---:|---:|
| Pressure drop (Pa) | 1.162 | 9.65083 | 0.507 |
| Peak velocity (m/s) | 1.985 | 0.0999453 | 0.080 |
| Gradient magnitude (Pa/m) | 1.935 | 4.02794 | 0.083 |

GCI is a discretization uncertainty estimate, not experimental error. The coarse mesh never reaches the defined entrance threshold of 0.099 m/s; the medium and fine entrance lengths differ by 5.84% relative to fine. Full entrance-length grid independence is not established. The fine mesh is selected for reporting.

## Evidence and scope
The supplied ZIP passed integrity checking. HDF5 case files confirm 2,000, 8,000 and 32,000 cells; inlet-pressure monitor files confirm final pressure values. Radial error metrics were recalculated from XY exports. Vector plots on the website use sampled XY data. The file named velocity contour was a duplicate pressure contour and is excluded. Native Workbench and Fluent files are retained privately rather than published; the project has not been reopened or independently rerun in ANSYS. This is numerical verification against analytical theory, not experimental validation or a production CFD study.
