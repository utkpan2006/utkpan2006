# Utkarsh Pandey

Aerospace Engineering student working on external aerodynamics CFD. I set up RANS cases, check mesh quality and y+, and validate results against NASA TMR and experimental data before trusting them.

## What I work on

- RANS simulations in ANSYS Fluent with SST k-ω and Transition SST
- Structured meshing, with attention to orthogonal quality and wall y+
- Mesh sensitivity studies and turbulence model comparisons
- MATLAB/Python post-processing for Cp, Cf and boundary layer profiles

## Projects

### [NACA 0012 Airfoil RANS Validation](https://github.com/utkpan2006/nasa-naca0012-cfd)
2D RANS in ANSYS Fluent on a structured quad C-grid, validated against NASA TMR and Gregory & O'Reilly experimental data at 0°, 10° and 15° AOA.
- Surface Cp follows the experimental data along the chord at all three angles
- At 10° and 15° the CFD resolves a sharper leading-edge suction peak than the sparse experimental taps capture
- MATLAB scripts for Cp, Cf and wall y+ plots

<img src="assets/naca0012_cp_a10.png" width="700" alt="NACA 0012 Cp at 10° AOA, CFD vs Gregory & O'Reilly">

### [Zero-Pressure-Gradient Flat Plate Boundary Layer](https://github.com/utkpan2006/nasa-zpg-flat-plate-cfd)
2D flat-plate boundary layer study in ANSYS Fluent, validated against NASA TMR benchmarks and analytical Cf (Blasius, White) in MATLAB.
- k-ω SST on a 200×50 mesh vs. Transition SST on a 200×400 mesh
- Transition SST tracks the laminar Blasius curve, then transitions to turbulent at Re_x ≈ 3×10⁶; k-ω SST is turbulent from the leading edge

<img src="assets/zpg_cf_vs_rex.png" width="700" alt="Flat plate Cf vs Re_x, SST k-ω and Transition SST vs analytical">

## Tools

| | |
|---|---|
| **Solvers & CAD** | ANSYS Fluent, SpaceClaim, Fusion 360 |
| **Programming & post-processing** | MATLAB, Python, Git |

## Contact

- LinkedIn: https://www.linkedin.com/in/utkarsh-pandey-26bb9331b/
- Email: uputkarsh000@gmail.com
