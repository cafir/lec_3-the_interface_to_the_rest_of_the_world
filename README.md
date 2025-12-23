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


  
    

