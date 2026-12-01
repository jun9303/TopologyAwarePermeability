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
0.25 in S<sub>a</sub>L<sub>c</sub>. Click one and the page shows the unit cell that the inverse design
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
returned cell was then solved with the OpenFOAM case described below, and the permeability shown is the
simulated value. Cells 026 and 101 were meshed with face merging disabled in snappyHexMesh. In cell 088, 14.9% of the cell volume is a closed pocket of pore space. In cell 047, the mesh cuts off a
pocket of 0.01% of the cell volume that joins the rest of the pore space only through gaps narrower than
one mesh cell. For these two cells, snappyHexMesh was given a single seed point, which meshes only the
connected pore space.
Over the 109 grid points, the simulated permeability differs from the target by a median of 1.0%, and 95
are within 5%. Three of the four misses above 10% are at the low surface-area edge
(S<sub>a</sub>L<sub>c</sub> = 1.0 to 1.25). The fourth is cell 088. Its porosity, as given to the model,
includes the closed pocket.

The paper checks the same procedure on 45 requests along the attained frontier, with a flow simulation
of each returned cell. The table compares the median miss from the target with two lookups, which return
the existing design that minimizes |ln(K/K\*)| + |S<sub>a</sub> − S<sub>a</sub>\*|/S<sub>a</sub>\*,
among the 46 frontier designs or among all 957 database designs, with its simulated K and measured
S<sub>a</sub>. The combined miss is the sum of the misses in K and S<sub>a</sub>. The frontier lookup is
not given for the grid targets, which lie inside the region and away from the frontier.

| Median miss from the target | | Inverse design | Frontier lookup | Database lookup |
|---|---|---|---|---|
| Paper: 43 requests between frontier designs (inside the validated domain) | K | 2.4% | 3.7% | 1.9% |
| | S<sub>a</sub> | 1.0% | 2.0% | 2.0% |
| | combined | 4.0% | 6.8% | 4.8% |
| This demo: 109 grid targets | K | 1.0% | n/a | 1.3% |
| | S<sub>a</sub> | 0.9% | n/a | 1.7% |
| | combined | 2.3% | n/a | 3.3% |

The accuracy and precision of the inverse design are expected to improve as more designs are sampled
and added to the database.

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
