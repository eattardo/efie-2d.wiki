## Introduction
This page serves to document the theory and details of the 2D numerical solver used for solving the so-called Electric Field Integral Equation (EFIE). Only body with arbitrary shape and cylindrical symmetry are considered.

Consider a cross-section of inhomogeneous body in the xy-plane. Assume only the z-component of the electric field can vary (Ez). Additionally, the arbitrary body is immersed in a known background (eventually lossy). The following picture depicts the scenario:
![Cross-Section of body](https://github.com/eattardo/efie-2d/blob/master/wiki_images/body_tm.PNG)

## Formulation
The EFIE can be written as follow:
![](https://github.com/eattardo/efie-2d/blob/master/wiki_images/efie.PNG)

where Einc is the v-th incident field and E is the total field. In the previous integral equation, the **Green's function** of the freespace in 2D is:

![](https://github.com/eattardo/efie-2d/blob/master/wiki_images/green_fun.PNG)

and the **contrast function** is defined as:

![](https://github.com/eattardo/efie-2d/blob/master/wiki_images/chi.PNG)

The object under analysis is discretized in small square cells

![](https://github.com/eattardo/efie-2d/blob/master/wiki_images/cyl_grid.PNG)

Finally, the integral equation is discretized with pulse basis function and tested with [Dirac](https://en.wikipedia.org/wiki/Dirac_delta_function) basis functions:

![](https://github.com/eattardo/efie-2d/blob/master/wiki_images/discr_procedure.PNG)

See [Richmond's paper](https://ieeexplore.ieee.org/document/1138427) for more details.

## Results
As an example, a cylinder with radius equal to the wavelength / (2*pi) is considered. The incident field is represented by a plane wave with direction phi=0. The cylinder has a  relative permittivity equal to 3 (and conductivity 0). The following picture depicts the results for the total electric field while comparing the numerical solution with the analytical one:
![](https://github.com/eattardo/efie-2d/blob/master/wiki_images/results.PNG)

where the example is taken from [Peterson's book](https://www.wiley.com/WileyCDA/WileyTitle/productCd-0780311221,miniSiteCd-IEEE2.html)