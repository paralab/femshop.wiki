## Problem components

* Mesh information - Built from a .msh file or using built-in generator.
* Boundary conditions - Each boundary section and each variable has the following. 
  1. BC type - Dirichlet or Neumann for FEM, Flux for FV
  2. BID - boundary id number. Boundary nodes/elements are grouped by bid.
  3. Value - could be a number or function generated from a symbolic string.
* Initial conditions - For time-dependent problems each variable has an initial value specified similarly to BCs.
* PDE expressions - For FEM these are weak form expressions. For FV these are flux(surface) and source(volume) expressions.

## Interface

Functions to set up each of the above.
```
mesh(HEXMESH, elsperdim=N)             # makes NxNxN hex mesh)
u = variable("u")                      # variable symbol a
testSymbol("v")                        # sets the symbol for a test function
boundary(u, 1, DIRICHLET, "sin(pi*x)") # BC for variable=u, bid=1, type=dirichlet, value=sin(pi*x)
coefficient("f", "-3*x + sin(pi*y)*z") # generates function for non-constant coefficients
weakForm(u, "-dot(grad(u), grad(v))-f*v") # an expression representing the residual weak form of the PDE
```

## Weak form input
  
If the residual variational form is something like this: -(grad(u), grad(v)) - (f, v) = 0

for test function v and unknown u, it would be input like this
```
weakForm(u, "-dot(grad(u), grad(v)) - f*v")
```

## Conservation form input
  
For FV only, if the conservation law is something like this: d/dt(int(u dx)) = int(S dx) - int(F ds)

for source function S=(b-u) and flux function F=(au).n, it would be input like this
```
flux(u, "dot(a, normal())*u")
source(u, "b-u")
```
See the Layers page to see what happens next.