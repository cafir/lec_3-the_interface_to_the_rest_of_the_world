# lec_3-the_interface_to_the_rest_of_the_world
Lecture 3 - The Interface to the Rest of the World by Bahram Haddadi

Initial Conditions
Initial conditions is the state of the system before and after the simulation, it is the starting values for a solution in time.

- Starting value for the solver
  - Transient simulation
    Transient simulation are the initial state of the system for every time step (the next time step values are calculated based on the previous time value)
    pin point:
              - initial state of the system
              - next time step values are calculated based on the previous time value
  - Steady state simulations
    Steady state simulations is a simulation which is not changing throughout the time, therefore the the inital conditions are the initial guess for numerical system.
    After each iteration the initial value will be replaced by the newly calculated values.
    pin point:
              - initial guess for the numerical system
              - initial values will be replaced by newly calculated values
              - better the initial values -> the faster the convergence

  The initial condition will effect the final result on Transient simulations.
  On the otherhand initial condition will not effect the final result on Steady state simulation, but it will have the effect on getting the final results.
- Value is assigned to the center of every cell
  Basically on CFD simulation the initial condition will be assigned to the center of every cell
  method to assign it:
    - A uniform value for the whole field
    - Individual value per cell

Boundary Conditions
If Initial conditoon are a boundaries to the time domain, than boundary condition do the same but in the space domain.
Boundary conditions define your simulation domain interact with the rest of the world.
The different with the initioal condition the values usually assigned on the surface (located at the boundary faces of the domain)
3 types of boundary condition:
  - Dirichlet: fixed value on the boundary
  - Neumann: fixed gradient on the boundary
  - Mixed: combined fixed value and gradient
pin point:
  - most boundary conditions are either steady state or tansient
  - ill-defined boundary conditions output base on convergence:
    - Numerical convergence: unstable simulations (numerical divergence)
    - Physical convergence: incorrect results


This lecture will use the pitzDaily from the pimpleFoam module.
For the pimpleFoam when running it in the turbulence model, we need the turbulence properties.
- K
- epsilon
- nut (turbulent viscosity where nu = kinematic viscosity and T standing for turbulence)
- p (pressure) 
- u (velocity)

but for now we can skip the turbulence model and just use the pressure and velocity initial.

Time Stepping and CFL condition
- Time step
  - how much the information travles accross a computaional grid cell
  - too big-time stepp
    good time stepping if there is 3 cell [v]->[v]->[v]
    if it to big [v]->[]->[v] by passing the second cell (the information propagates than one grid cell)
    it will cause divergence (inaccurate solution) and non-physical results
  - too small-time step
    make computationally expensive (take more time to finish)
- Information transport should not "overtake" the physical transport
  - Courant-Friedrichs-Lewy (CFL) conditon - Co
    - One-dimensional: Co = u (t2-t1)/(x2-x1)
    - Less or equal to one
    - Finer mesh -> smaller time step
    - intial time step: max velocity and smallest mesh size

