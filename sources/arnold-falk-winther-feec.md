# Arnold, Falk and Winther — compatible finite elements

## Source and review scope

- Authors: Douglas N. Arnold, Richard S. Falk, Ragnar Winther.
- Title: *Finite element exterior calculus, homological techniques, and applications*.
- Publication: *Acta Numerica* **15** (2006), 1–155.
- DOI: [10.1017/S0962492906210018](https://doi.org/10.1017/S0962492906210018).
- Legal author-hosted full text: [Rutgers PDF](https://sites.math.rutgers.edu/~falk/papers/acta.pdf).
- Selected material inspected: §5.4, printed pp. 64–67, including Theorem 5.6; §7.6, printed pp. 84–86, including Theorem 7.3. These are selected passages, not a whole-paper review.

## Original source note

Finite element differential forms are organized into a discrete de Rham complex. The useful compatibility is stronger than reproducing the identity that the exterior derivative squares to zero: suitable projections must commute with differentiation and remain bounded independently of mesh refinement. Theorem 5.6 constructs such smoothed projections. Section 7.6 uses the resulting discrete Hodge decomposition and Poincaré inequality to establish stability for the mixed Hodge Laplacian.

For the stove work, this supplies design criteria for discrete mass flux, circulation, and elliptic operators. It does not establish stability or convergence of a complete reacting-flow method. Boundary conditions, nonlinear transport, constitutive laws, and time integration still require their own analysis. The 2006 text explicitly assumes an additional boundary-compatible projection construction when discussing essential boundary conditions.
