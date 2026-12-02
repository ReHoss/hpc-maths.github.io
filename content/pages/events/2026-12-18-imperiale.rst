:title: Chebyshev polynomials for the time discretization of the wave equation: application to local time stepping
:category: event
:date: 2026-12-18 14:00
:place: Salle de conférence CMAP (aile5, 2e étage)
:speaker: Sébastien Imperiale (Inria, ANANKE)
:shortdescription: Exposé dans le cadre du séminaire HPC@Maths.

.. title:: Chebyshev polynomials for the time discretization of the wave equation: application to local time stepping

Explicit time integration of wave propagation problems, such as ultrasonic non-destructive testing, is severely constrained by local mesh refinement. The CFL condition imposed by the smallest elements limits the time step across the whole computational domain. In this talk, we show that Chebyshev polynomials arise naturally from the classical leap-frog scheme when intermediate iterates are eliminated. This observation leads to a stabilized leap-frog scheme whose CFL condition is improved. Applied only in the refined regions, it yields a local time stepping strategy that conserves a discrete energy and is formally equivalent to existing approaches. For non-conforming refinements with mortar finite elements, a suitable modification of the stabilizing polynomial ensures second-order space-time convergence under an almost optimal CFL condition. Numerical results also illustrate the method for conforming refinements.
