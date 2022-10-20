

In the TBVax model, state transitions can be defined by
1. linear differential equations (i.e. a matrix multiplication of a transition matrix and a vector / matrix of state variables
2. nonlinear differential equations

Usually, both linear and nonlinear diff eqs define the dynamics.
The so-called exponential matrix method can be used to predict the time course due to the subset of linear diff eqs.
The following approach can be used for the **combination** (with y a vector of state variables):
* at t=0, calculate **dy1/dt** for nonlinear diff eqs and calculate the change in y1 at t=h : **delta y1(h) = h dy1(0)/dt**  
[NOTE that y1 is a subset of y that depends on nonlinear diff eqs]
* calculate **y2(h)** from y2(0) and the exponential matrix  
[NOTE that y2 is a subset of y that depends on linear diff eqs ; y1 and y2 may have state variables in common!]
* calculate **y(h) = y2(h) + delta y1(h)**
* use **y(h)** as the initial condition for the next time step h to move to **y(2h)**

The huge advantage of this method is that for e.g. **progression** the linear differential equations are used (which give an exact estimate of y(h) instead of the stupid estimate y(0) + h dy(0)/dt) which means there is less risk of overshooting (causing tiny time steps in an automatic stepper algorithm).
Without the matrix exponential method, tiny time steps would be taken for the very large TB progression rates in HIV+ … 

The _challenge_ is to code this approach:
* implement for RK4 with h=0.25
* idem, RK4 with any time step allowing output half way thru the year
* implement for RK with adaptive step size (not simple?)

