# One Exact Law Caps How Differently 3D Turbulence Mixes Heat, Salt, and Elements

Lean 4 formalization of the theorems of the paper with this title by Dave Goel ([doi:10.5281/zenodo.25510818](https://doi.org/10.5281/zenodo.25510818)).

A flow that carries heat, salt or other substances mixes each of them with its own eddy diffusivity $`K_i`$. This is the mean vertical flux that the motion of the fluid carries, divided by the mean gradient, with a minus sign. Its molecular diffusivity is $`\kappa_i`$. The main theorem limits how far the numbers $`K_i`$ can differ in a statistically stationary flow. It needs vertical nonzero mean gradients, all $`K_i > 0`$, no net through-flow in the periodic box, and uniform $`H^2`$ bounds in a layer with fixed fluxes. For two substances with $`\tau = \kappa_j/\kappa_i < 1`$ it says $`\tau \le K_j/K_i \le 1/\tau`$. For any number of substances the matrix with entries $`(K_i+K_j)/(\kappa_i+\kappa_j)`$ is positive semidefinite.

The proofs start from the differential equations and the boundary conditions. No theorem assumes a balance, an energy budget or a sign that the paper derives.

## What is compared

`lean/RegistryChallenge.lean` has the definitions and 30 theorems. It imports Mathlib only. The library in `lean/MixingLaw/` proves the theorems, and `lean/RegistrySolution.lean` collects them.

The theorems are about a divergence-free velocity and scalars that solve the advection-diffusion equation in a periodic box (P), in a layer with fixed values at the plates (D) or in a layer with fixed fluxes (N). "Stationary" means that the scalars are bounded in $`L^2`$ uniformly in time and that the long-time averages of their fluxes exist. "Vertical" means that the mean gradients are vertical and not zero. In (N) the mean gradient in $`K_i`$ is the one that belongs to the fixed flux.

1. **Lemma 1.** The variance and cross-variance balances, on finite windows and for stationary flows.
2. **Lemma 2.** The relations between $`K_i`$, the Nusselt number and the mean square gradient, for stationary flows with vertical gradients. Geometry (P) needs zero net through-flow, and (N) needs $`H^2`$ bounds that are uniform in time.
3. **Theorem 1.** The formula for the gradient correlations, the bounds for $`K_j/K_i`$ and for the Nusselt numbers, and the lower bound for the absolute value of the correlations. The hypotheses are those of Lemma 2 and $`K_i > 0`$. In an explicit family of shear flows in the periodic box, the steady one attains the upper bound for $`K_j/K_i`$, and fast oscillation approaches the lower one.
4. **Theorem 2.** The matrix condition for any number of scalars under the hypotheses of Theorem 1, the exact region that it describes for three scalars with $`\kappa_1 > \kappa_2 > \kappa_3`$, and the triple $`(K_1, K_2, K_3) = (1, 10, 1)`$ that it excludes for $`\kappa = (1, 1/10, 1/100)`$.
5. **The energy budget** of stationary unforced Boussinesq flow with rotation and a magnetic field, for bounded energy, zero net Poynting flux, nonzero mean gradients of heat and salt, and $`\kappa_S < \kappa_T`$. Theorems 3 and 4 are about the same flows, with positive dissipation.
6. **Theorem 3.** Bounds for salt fingering with density ratio $`R_\rho > 1`$ and for semiconvection with inverse density ratio $`R_0 > 1`$. There is no such state with $`R_\rho \ge 1/\tau`$ or $`R_0 \ge 1/\tau`$.
7. **Theorem 4.** The turbulent flux ratio tends to 1 along every branch of salt-fingering states that approaches $`R_\rho = 1/\tau`$, and the ratio of thermal flux to dissipation has a positive lower bound.
8. **Theorem 5.** The mean square of the gradient of the buoyancy $`\alpha\theta - \beta s`$, with $`\beta > 0`$, for two scalars in a stationary flow with vertical gradients, forced or not.
9. **Theorem 6.** For stationary flows with nonzero mean gradients in any directions, the matrix of the gradient correlations is positive semidefinite if all $`K_{ii} > 0`$.
10. **Theorem 7.** The identities on a finite time window for vertical mean gradients and $`\nabla c_i \not\equiv 0`$, without stationarity.

The guide in the folder [lean](lean/) says what each hypothesis means and which sentences of the paper are not covered. The two remarks after Theorems 1 and 2 and the simulations are not part of the formalization.

A layer may have side walls. The definition of its cross-section then contains the divergence theorem in the plane, which Mathlib does not have for general regions. For rectangles $`[0,a]\times[0,b]`$ it is proved here, and layers with horizontal periods do not need it.

## Check it

```bash
cd lean
./scripts/check.sh
```

Copyright (C) Dave Goel 2026–now. Licensed under the Apache License 2.0; see `LICENSE`.
