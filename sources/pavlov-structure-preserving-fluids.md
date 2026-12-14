# Pavlov and collaborators — geometric fluid discretization

## Source and review scope

- Authors: Dmitry Pavlov, Patrick Mullen, Yiying Tong, Eva Kanso, Jerrold E. Marsden, Mathieu Desbrun.
- Title: *Structure-preserving discretization of incompressible fluids*.
- Publication: *Physica D* **240**(6) (2011), 443–458.
- DOI: [10.1016/j.physd.2010.10.012](https://doi.org/10.1016/j.physd.2010.10.012).
- Legal institutional record: [CaltechAUTHORS](https://authors.library.caltech.edu/records/bskqw-ya459).
- Version inspected: [arXiv:0912.3989v2](https://arxiv.org/pdf/0912.3989v2), dated 26 March 2010, 34 pages. Page references below belong to this author manuscript, not journal pagination.
- Selected material inspected: §1, pp. 1–3; §4.3, pp. 23–26, especially Theorem 2 and its proof; opening of §5, p. 26.

## Original source note

The method replaces volume-preserving diffeomorphisms by a finite-dimensional matrix group representing transfers between mesh cells. Local-transfer constraints enter a variational derivation of the discrete Euler equations. In §4.3, discrete circulation and advected curves are defined together, permitting a proof of a discrete Kelvin theorem for the spatially discretized equations. Section 5 then introduces time discretization.

This is a concrete example of geometry determining numerical operators and invariants. Its ideal incompressible setting does not include the stove's full dissipation, thermal expansion, chemistry, or open-boundary energy budget. Preserving circulation is therefore a useful verification case for an appropriate limiting model, not a physical invariant to impose on every burning-flow calculation. Accuracy still requires convergence and benchmark checks.
