# 3D biventricular mechanics coupled to a closed-loop 0D LPN

A ready-to-run [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics) case: a porcine
biventricular finite-element model with rule-based myofiber orientations, coupled to a closed-loop
0D LPN solved by [svZeroDSolver](https://github.com/SimVascular/svZeroDSolver). The material
and active-tension parameters are already calibrated to this subject's LV pressure and LV/RV volume
measurements and are filled into the input files. It simulates three cardiac cycles.

## Contents

| File | What it is |
|---|---|
| `prestrain.xml` | Stage 1. Finds the prestrain for which the imaged (mid-diastolic) geometry is in equilibrium with the mid-diastolic cavity pressures. |
| `cycle.xml` | Stage 2. Three cardiac cycles (960 steps of 2.203 ms, cycle length 0.705 s), coupled to the 0D LPN. Reads the result of stage 1. |
| `svzerod_3Dcoupling.json` | Closed-loop 0D circulation: two atria, four valves, systemic and pulmonary arteries and veins. The ventricles are the 3D model. |
| `fiber_stress_lv.dat`, `fiber_stress_rv.dat` | Active fiber tension over time (Pa) for the LV and RV. |
| `epi_robin.vtp` | Spring stiffness and damping at every epicardial node. |
| `mueluOptions.xml` | Settings of the Trilinos multigrid preconditioner. svMultiPhysics reads it from the run directory. |
| `mesh/` | Tetrahedral mesh (109k nodes, 584k linear elements, in mm), its four boundary surfaces, fiber and sheet directions, and the domain label of every element. The valve-plane slabs (domain 2) are isotropic, so their fiber vectors are just placeholders because svMultiPhysics requires a unit vector in every element. |

Units are SI (m, kg, s, Pa). the mesh is scaled from mm inside the XML.

Mesh domains (`mesh/DOMAIN_ID.dat`): 1 LV myocardium, 2 valve-plane slabs, 3 stiff LV basal ring,
4 RV myocardium, 5 stiff RV basal ring. Boundary surfaces: `endo_lv` and `endo_rv` (cavity pressure from
the 0D model), `epi` (springs along the normal), `top` (springs on top of the valve-plane slabs).

Calibrated parameters (Holzapfel-Ogden, fiber terms only. The sheet and shear terms are switched off):

| | LV | RV |
|---|---|---|
| `a4f` (Pa) | 17478.6 | 15082.7 |
| peak active tension (Pa) | 40153.3 | 24386.0 |
| `b` | 8.096 | 8.096 |
| `b4f` | 0.01 | 0.01 |
| `a` (Pa, fixed) | 59 | 59 |

## Solver versions

Tested with these commits:

- svMultiPhysics `108abee` (`main` of SimVascular/svMultiPhysics on 2026-12-14)
- svZeroDSolver `b5f6290` (branch `valve-freezing` of the fork
  [dseyler/svZeroDSolver](https://github.com/dseyler/svZeroDSolver/tree/valve-freezing))

The svZeroDSolver fork is required. The valves in `svzerod_3Dcoupling.json` are ideal diodes
(`PiecewiseValve`) whose open/closed state is fixed at the start of every time step
(`freeze_state`, `freeze_piecewise_valve_state`). Without this the coupled Newton iteration
alternates between valve states when a valve switches and the run fails. The option is not in
SimVascular/svZeroDSolver yet (issue
[#228](https://github.com/SimVascular/svZeroDSolver/issues/228)).

## Build

`cycle.xml` loads the svZeroDSolver interface library from
`../svZeroDSolver/build/src/interface/libsvzero_interface.so`. That path is correct if the two
solvers are cloned next to this folder and built as below. If your library is elsewhere, or you are
on macOS (`.dylib`), change the `<Shared_library>` line in `cycle.xml`; it is the only path to edit.

```
<work dir>/
  svZeroDSolver/
  svMultiPhysics/
  TR-1311_RBM_best_case/      <- this folder
```

svZeroDSolver:

```
git clone -b valve-freezing https://github.com/dseyler/svZeroDSolver.git
cd svZeroDSolver && git checkout b5f6290
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j8
```

svMultiPhysics, with Trilinos (the case uses the `trilinos-ml` preconditioner). It needs MPI, VTK
and a Trilinos install; see the svMultiPhysics README for the Trilinos packages required.

```
git clone https://github.com/SimVascular/svMultiPhysics.git
cd svMultiPhysics && git checkout 108abee
mkdir build && cd build
cmake .. -DSV_USE_TRILINOS:BOOL=ON -DTrilinos_DIR=<Trilinos install dir>
make -j8
```

The executable is `svMultiPhysics/build/svMultiPhysics-build/bin/svmultiphysics`.

## Run

From this folder, run the two stages in order with the same number of MPI processes:

```
mpirun -np 28 ../svMultiPhysics/build/svMultiPhysics-build/bin/svmultiphysics prestrain.xml
mpirun -np 28 ../svMultiPhysics/build/svMultiPhysics-build/bin/svmultiphysics cycle.xml
```

## Output

- `prestrain/result_100.vtu`: the prestrain (cell arrays `Prestrain_F_g<g>`), read by `cycle.xml`.
  `prestrain/prestrain_residual.csv` lists the residual of every prestrain step.
- `results/result_NNN.vtu`: displacement, stress, strain and fiber shortening every 32 steps
  (10 per cycle), plus restart files.
- `results/svZeroD_data`: every pressure and flow of the 0D model at every step, one named column
  each. `pressure:V_LV:LV_3D` and `pressure:V_RV:RV_3D` are the LV and RV cavity pressures,
  `flow:V_LV:LV_3D` and `flow:V_RV:RV_3D` the cavity volume rates, `pressure:AV:AR_SYS` the aortic
  pressure.


