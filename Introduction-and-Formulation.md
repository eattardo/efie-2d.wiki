This page serves to document the theory and details of the 2D numerical solver used for solving the so-called Electric Field Integral Equation (EFIE). Only body with arbitrary shape and cylindrical symmetry are considered.

* Consider a cross-section of inhomogeneous body in the xy-plane. Assume only the z-component of the electric field can vary (Ez). Additionally, the arbitrary body is immersed in a known background (eventually lossy). The following picture depicts the scenario:
![Cross-Section of body](https://github.com/eattardo/efie-2d/blob/master/wiki_images/body_tm.PNG)

* The field component will be only Ez (TM), and we will try to write an EFIE for this simple 2D problem:
The volume equivalence principle is applied;

