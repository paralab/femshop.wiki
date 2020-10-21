## Problem components

* Mesh information - Built from a .msh file or directly using built-in generator.
* Boundary conditions - Each boundary section and each variable DOF has the following. 
  1. BC type - Dirichlet, Neumann, ~~Robin~~
  2. BID - boundary id number. Boundary nodes/elements are grouped by bid.
  3. Value - could be a number or function generated from a symbolic string.
* Initial conditions - For time-dependent problems each variable has an initial value specified similarly to BCs.
* Weak form - A weak form expression, equal to zero.

## Interface

Macros are used like so, [optional in brackets].
```
@mesh(HEXMESH, N)                       # .msh file or generate a basic mesh(example makes NxNxN hex mesh)
@variable(u, [SCALAR])                  # variable symbol and type
@testSymbol(v, [SCALAR])                # sets the symbol for a test function
@boundary(u, 1, DIRICHLET, "sin(pi*x)") # BC for variable=u, bid=1, type=dirichlet, value=sin(pi*x)
@coefficient(f, [SCALAR], "-3*x + sin(pi*y)*z") # generates function for non-constant coefficients
@weakForm(u, "-dot(grad(u), grad(v))-f*v") # an expression representing the integral weak form of the PDE
```

## Weak form input
  
If the variational form is something like this: -(grad(u), grad(v)) = (f, v)

for test function v, forcing function f, and unknown u, it would be input like this
```
@weakForm(u, "-dot(grad(u), grad(v)) - f*v")
```
See the Layers page to see what happens next.