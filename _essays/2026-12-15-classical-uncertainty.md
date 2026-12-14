---
title: From classical uncertainty bounds to an entropic lower bound
summary: One position-momentum uncertainty bound does not capture the entropic lower bound, but a coordinate invariant one does
category: Classical mechanics
tags: [Classical mechanics, Entropy, Uncertainty relations, Reverse Physics]
draft: false
---

In [an earlier essay](/essays/2024-11-15-h-thermo), we saw that imposing a lower bound on classical entropy produces a lower bound on position-momentum uncertainty: $$\sigma_q\sigma_p\geq\hbar/e$$. Here the uncertainties are the standard deviations, and $$h=2\pi\hbar$$ sets the phase-space area corresponding to zero entropy for a uniform distribution. Once this physical reference is fixed, requiring non-negative entropy prevents an ensemble from becoming arbitrarily concentrated. The uncertainty relation follows because, at a fixed entropy, independent Gaussian distributions minimize the product of the two spreads. But can we go in the opposite direction? If we impose an uncertainty relation, have we already imposed the lower bound on entropy?

Position and momentum alone are not enough. Consider a Gaussian distribution concentrated in a thin diagonal strip in phase space. Position has a substantial spread, and so does momentum. Their product can satisfy the uncertainty bound even when the distribution is concentrated enough to have negative entropy. The correlation conceals this concentration when we examine the two spreads separately: knowing the position tells us a great deal about the momentum. We can expose it by choosing different canonical coordinates that remove the correlation. These preserve phase-space area and entropy, but the product of the new spreads falls below the bound. The original uncertainty relation missed the problem because it examined only one pair of variables.

Can we require the uncertainty relation to hold in every coordinate system? For one degree of freedom, let $$\rho_{qp}$$ and $$\rho_{fg}$$ describe the same ensemble in canonical coordinates and in new, not necessarily canonical coordinates. For finite spreads, let $$G_{fg}$$ be the product of two independent Gaussians with the same means and variances as $$\rho_{fg}$$. Writing $$S[\cdot]$$ for the Shannon differential entropy in the indicated coordinates, measured in nats, we can break down the entropy differences exactly:

$$
\begin{aligned}
S[G_{fg}] &= S[\rho_{qp}] \quad+\underbrace{\bigl(S[\rho_{fg}]-S[\rho_{qp}]\bigr)}_{\text{coordinate change}} \quad+\underbrace{\bigl(S[G_{fg}]-S[\rho_{fg}]\bigr)}_{\text{replacement by independent Gaussians}}.
\end{aligned}
$$

The first difference accounts for the local stretching of phase space. For a smooth coordinate change, it is $$E[\ln\lvert\{f,g\}\rvert\mid\rho_{qp}]$$, because the magnitude of the Poisson bracket is the local area scale factor. This contribution can have either sign, depending on whether the transformation stretches or shrinks the distribution. The second difference is the non-negative Kullback--Leibler divergence $$D(\rho_{fg}\Vert G_{fg})$$: replacing the distribution by independent Gaussians with the same spreads can only increase its entropy. The entropy of the Gaussian, with the physical units accounted for by $$h$$, is given by $$S[G_{fg}]=\ln(2\pi e\,\frac{\sigma_f\sigma_g}{h})$$. Combining these gives the generalized classical uncertainty relation:

$$
\sigma_f\sigma_g\geq\frac{\hbar}{e}\exp\!\left(E[\ln\lvert\{f,g\}\rvert\mid\rho_{qp}]\right).
$$

The Poisson bracket enters the classical relation much as the commutator enters the quantum one. For canonical coordinates, the bracket is one and we recover the original bound. Does this more general relation contain enough information to recover the entropy?

A striking result in analysis tells us that, for a smooth, strictly positive density, we can choose suitable coordinates in which the distribution becomes a product of independent Gaussians. Why is that useful? The gap between the entropy bound and the uncertainty bound comes from comparing our distribution with independent Gaussians having the same separate spreads. In these new coordinates, that gap vanishes: the entropy-spread inequality becomes an equality. Once we account for the coordinate distortion, the spreads determine the original physical entropy exactly. If the generalized uncertainty bound holds in these coordinates too, the entropy must be non-negative. A negative entropy can no longer hide behind correlations or the shape of the distribution.

We need not restrict the result to smooth, strictly positive densities. Within the finite-entropy setting, more general distributions can be approached through suitable smooth approximations, with enough control to make the extra Gaussian contribution arbitrarily small. There may be no single coordinate system in which the bound is attained exactly, but we can get as close as necessary. Any negative entropy would eventually produce a violation. We therefore obtain an equivalence: a lower bound on physical entropy is the same requirement as the generalized uncertainty relation holding in every admissible coordinate system. One position-momentum inequality is weaker; the full family recovers precisely the information it loses. The [technical brief](https://assumptionsofphysics.org/autogen/briefs/004-ClassicalUncertaintyPrinciple.pdf) gives the formulas and the precise conditions.

This result connects to several others in reverse physics. The Poisson structure supplies exactly what we need to express the uncertainty requirement independently of our choice of coordinates. Preserving this family of bounds amounts to preserving that structure, which is the condition for Hamiltonian evolution. Entropy, uncertainty and dynamics are therefore linked by the same geometry. Classical statistical mechanics still admits ensembles that violate the entropic bound, so we have to impose it as an additional physical requirement. Quantum mechanics builds a lower bound into its state space, with the familiar position-momentum value $$\hbar/2$$: states below it are unavailable. The classical result helps us see what this restriction accomplishes. It connects the minimum uncertainty to a physical lower bound on entropy, and the preservation of that restriction to the structure of the dynamics.
