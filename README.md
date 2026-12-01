# TopologyAwarePermeability

Reproduction package for **"Topology-aware modeling of isotropic permeability in structured porous
media"** (Vijay & Lee). It contains the OpenFOAM case used to compute permeability and an interactive
inverse-design demo built on the paper's database.

**Live demo:** https://jun9303.github.io/TopologyAwarePermeability/

## What is here

```
openfoam-case/   the OpenFOAM v11 case used for every permeability evaluation in the paper
docs/            the static inverse-design demo served by GitHub Pages
```

## The interactive demo

The shaded region of the permeability–surface-area map is the part of the map that the paper's database
populates. The clickable targets are the points of a grid over that region, spaced 0.1 decade in K and
0.25 in S<sub>a</sub>L<sub>c</sub>, and a second set outside it (below). Click one and the page shows the unit cell that the inverse design
returned for it: the cell as a 3×3×3 block that can be rotated, the simulated permeability and the
surface area measured on the built geometry, each with its deviation from the target, the measured
porosity, whether the target is inside the validated domain, and the unit-cell mesh to download. The
browser builds the block from 27 copies of the cell placed side by side. It is for display, and the
copies are not joined into one solid.

The page is static, with no server and no software to install. The cells were computed in advance by
running the paper's inverse-design search once for each grid point, with that point as the target. For
each target, the search proposes candidate cells and builds each of them. It removes the ones that fail
the geometric admissibility screen and measures porosity and surface area on the rest. The permeability
of each candidate is predicted by the Gaussian-process model and corrected with the simulated
permeability of nearby database cells (the grey dots on the map). The best candidates are refined by
adjusting the level-set offset and the blend, and the cell closest to the target is returned. Each
returned cell was then meshed and solved with the OpenFOAM case described below, and the permeability
shown is the simulated value. The 109 grid points inside the shaded region are joined
by 91 points outside it (grey on the map): two layers below its lower edge, mostly in the empty corner of
low permeability and low surface area, and the high surface-area part of the map down to
K/L<sub>c</sub><sup>2</sup> = 10<sup>&minus;3.4</sup>, across the validity limit.

The table compares the median miss from the target with two selections from the existing database.
Database lookup returns the existing design that minimizes |ln(K/K\*)| + |S<sub>a</sub> − S<sub>a</sub>\*|/S<sub>a</sub>\*.
Correlation-based selection solves the paper's fitted relation ln K = a + b ln ε + c ln S<sub>a</sub> for the
porosity ε\* that gives K\* at S<sub>a</sub>\* and returns the existing design that minimizes
|ln(ε/ε\*)| + |ln(S<sub>a</sub>/S<sub>a</sub>\*)|. Both report the simulated K and measured S<sub>a</sub> of that
design, while the inverse-design cell is scored on its new flow simulation. The combined miss is the sum
of the misses in K and S<sub>a</sub>.

| Median miss from the target | | Inverse design | Correlation-based selection | Database lookup |
|---|---|---|---|---|
| Inside the region (109) | K | 1.0% | 15.7% | 1.3% |
|  | S<sub>a</sub> | 0.9% | 0.7% | 1.7% |
|  | combined | 2.3% | 16.4% | 3.3% |
|  | within 5% in both | 91 | 25 | 95 |
| Outside the region (91) | K | 1.4% | 25.3% | 1.5% |
|  | S<sub>a</sub> | 1.0% | 1.0% | 2.6% |
|  | combined | 3.6% | 27.5% | 5.1% |
|  | within 5% in both | 68 | 8 | 56 |
| All (200) | K | 1.2% | 20.1% | 1.3% |
|  | S<sub>a</sub> | 0.9% | 0.8% | 2.0% |
|  | combined | 2.7% | 21.9% | 3.9% |
|  | within 5% in both | 159 | 33 | 151 |

The accuracy and precision of the inverse design are expected to improve as more designs are
sampled and added to the database.

The meshes on this page are reduced to about 20 000 triangles for the web (up to 60 000 for a few complex
cells) and repaired so that each one is a closed (watertight) solid. Each entry in `docs/designs/manifest.json` lists the blend weights and
the level-set offset that define the cell, from which the morphing pipeline rebuilds the
full-resolution surface.

## The OpenFOAM case

Stokes-regime flow through a tri-periodic unit cell, driven by a body force chosen so that the
dimensionless pressure-gradient parameter is unity. Permeability then follows from Darcy's law.

* **Solver** `foamRun` / `incompressibleFluid`, laminar Newtonian.
* **Mesh** `blockMesh` background hex grid, `snappyHexMesh` conformal to the lattice STL.
* **Boundary conditions** fully cyclic in x, y and z.
* **Decomposition** 4 subdomains (`system/decomposeParDict`). `Allrun` gets the rank count from that
  file, so editing it is enough to run on more or fewer ranks.

Place a watertight lattice STL at `constant/triSurface/porousUnitLattice.stl` and run `./Allrun`.

### A note on `srun`

`Allrun` clears `SLURM_CPUS_PER_TASK`, `SLURM_TRES_PER_TASK` and the three `SLURM_MEM_PER_*`
variables before it launches the parallel solve, and it passes `--kill-on-bad-exit=1`. Under SLURM,
these variables can come in from the submitting job's environment and conflict with the step request.
`srun` then aborts and the solver does not start. If one rank fails during the solve, the other ranks
wait in a collective call indefinitely, and the step has to be stopped explicitly. In both cases the job
reports no error and the case produces no result. The published version keeps both settings for this
reason.

## Citation

S. Vijay and S. Lee, *Topology-aware modeling of isotropic permeability in structured porous media*,
submitted to the Journal of Computational Design and Engineering (2026).

S. Lee and S. Vijay, *Topology-aware permeability modeling in structured porous media for passive
flow control*, Annual Research Briefs, Center for Turbulence Research, Stanford University (2025),
pp. 351–361.
