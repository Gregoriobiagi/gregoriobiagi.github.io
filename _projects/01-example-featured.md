---
layout: project
title: "Aerodynamic Optimization of a Transonic Turbine Vane for a Rotating Detonation Combustor"
summary: "Explored a 10D design space using GP-BO to optimize the aerodynamic performance of a transonic turbine vane downstream of a rotating detonation combustor. Every CFD simulation done was an URANS simulation."
category: engineering      # must match an id in _data/sections.yml
featured: true             # true = also shown at the top under "Featured"
order: 1                   # lower numbers come first
date_label: "2026"
context: "Master Thesis"
team: "Solo"
tools: [Ansys Fluent, Gmsh, OpenFOAM, Python, MATLAB]
image: /assets/img/placeholder.svg   # replace with your own picture
links:
  - label: Source code
    url: https://github.com/Gregoriobiagi
---

## The problem

Rotating detonation combustors (RDCs) are a promising alternative to the constant-pressure combustion of conventional gas turbines, because the detonation produces a pressure gain instead of a pressure loss. The price is the exhaust: it leaves the annulus as a fast, strongly pulsating flow, with periodic swings in total pressure and flow angle. A turbine vane designed for steady inflow, like the classic VKI LS89, was never shaped for that, and any extra loss it adds eats into the gain the combustor provides.

This thesis, carried out at Politecnico di Torino, asks how a transonic high-pressure turbine vane should be reshaped to work well under this oscillating inflow, in a linear cascade configuration. Performance is judged on two losses that have to be minimized together: the kinetic energy loss ζ<sub>ν</sub> and the flow-angle deviation ζ<sub>α</sub>.

## What I did

**Parametrization.** I described the LS89 profile with clamped cubic B-splines (7 control points on the suction side, 5 on the pressure side) and selected 10 active degrees of freedom: seven suction-side control-point coordinates, two on the pressure side, and the stagger angle. The leading and trailing edges are closed with an ellipse and a circle, and a cheap geometric validity check filters out invalid profiles before anything is meshed.

**Automated CFD pipeline.** Each geometry is meshed with the Gmsh Python API, converted to Fluent format through OpenFOAM (`gmshToFoam`, then `foamMeshToFluent`), and solved in Ansys Fluent as a SLURM array job on the university HPC cluster. The domain is a quasi-3D cascade with a transition duct and plenum, the turbulence model is k-ω SST, and the pulsating inlet is imposed through a UDF. Every design point is an unsteady (URANS) run, and I checked periodic convergence cycle by cycle with the four-criterion method of Clark and Grover (2007). Grid dependence was assessed with the GCI procedure of Celik et al. (2008).

![Nominal LS89 blade and the family of explored geometries](/assets/img/placeholder.svg)
<!-- TODO: replace with figures/next_batch_darg_chosen_shapes.png (nominal blade vs. explored shapes) -->

**Surrogate and optimization.** An initial set of 30 simulations (the nominal blade plus 29 Sobol points) trained one Gaussian process per objective, with a Matérn 5/2 ARD kernel. With so few points in 10 dimensions, scikit-learn's default hyperparameter bounds gave degenerate fits, so I used data-driven Gamma priors on the length scales and noise (the *darg*/*garg* approach of Gramacy) and fitted the models by MAP estimation. A multi-objective Bayesian optimization loop, a ParEGO-style variant with random-weight scalarization and expected improvement, then proposed batches of 10 designs from a 4096-point Sobol candidate pool. Each batch was simulated and fed back to the model, while the dominated hypervolume was tracked as the stopping criterion.

**Refinement.** Once the loop converged, I built a response surface with Genetic Aggregation and ran MOGA and SLSQP on it. The best candidate from each optimizer was then simulated.

## Results

The optimization was declared converged after 110 design points, when the hypervolume gain per batch had become very small. Design point 78 reached the lowest kinetic energy loss ζ<sub>ν</sub> of the whole Bayesian optimization campaign, nominal LS89 included. The two designs proposed by the MOGA and SLSQP optimizers on the response surface turned out very similar in shape and performance.

<!-- TODO: add the headline numbers here, e.g. "ζ_ν reduced by X% and ζ_α by Y% with respect to the nominal blade", plus the hypervolume at convergence. -->

![Pareto front of the evaluated designs, with the nominal blade highlighted](/assets/img/placeholder.svg)
<!-- TODO: replace with figures/next_batch_darg_chosen_objective_space.png or a final Pareto-front plot -->

## What I learned

With a small dataset, the priors matter a great deal: the default settings of a standard library can produce a degenerate model, and a data-driven, citable choice of priors fixed it without touching the data.

Auditing a pipeline pays for itself. I found that the random scalarization weights were being reused identically in every batch, re-proposed the next batch before spending any CFD time on it, and confirmed that every completed simulation was still valid training data. When each evaluation is an expensive unsteady simulation, it is worth verifying the optimizer as carefully as the solver.