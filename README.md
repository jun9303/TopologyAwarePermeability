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
populates. Click a target inside it and the page returns the nearest precomputed unit cell. It shows
the cell as a 3×3×3 block that can be rotated, the porosity and surface area measured on the built
geometry, the predicted permeability with a 95% interval, whether the request is inside the validated
domain, and the unit-cell mesh to download. The browser builds the block from 27 copies of the cell
placed side by side. It is for display, and the copies are not joined into one solid.

The page is static, with no server and no software to install. The 119 cells were computed in advance by
the inverse model on a grid of targets spread evenly over the shaded region, and the browser picks the
one nearest to a click. For each target, the model proposes candidate cells and builds each of them. It
removes the ones that fail the geometric admissibility screen, measures porosity and surface area on the
rest, and returns the one closest to the target. The permeability shown is the model's prediction for
that cell. The demo cells were not run through a flow simulation.

The paper checks the same procedure on ten requests along the attained frontier, with a flow
simulation of each returned cell. The simulated permeability matched the request to a median of 2.1%
over all ten requests and 1.3% over the nine inside the validated domain.

The meshes on this page are reduced to about 20 000 triangles for the web and repaired so that each one
is a closed (watertight) solid. Each entry in `docs/designs/manifest.json` lists the blend weights and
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

S. Lee and S. Vijay, *Topology-aware permeability modeling in structured porous media for passive
flow control*, Annual Research Briefs, Center for Turbulence Research, Stanford University (2025),
pp. 351–361.
