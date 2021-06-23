## Options

These are the configuration options we are considering, but some of them are not yet available. Most can be set, but some have no effect or will result in error messages saying they are not yet implemented. See the constants page for current possible values.
* dimension - 1,2,3
* geometry - square, irregular
* mesh type - unstructured, uniform grid
* solver type - CG, DG, FV
* trial function - legendre polynomials, (no others ready)
* test function - same as trial
* elemental node arrangement - lobatto(LGL), gauss, uniform
* quadrature nodes - same as above
* p-adaptive? - yes/no (not ready)
* basis order - min and max for p-adaptive, min only otherwise
* linearity? - yes/no
* dt-adaptive? - yes/no (not ready)
* time stepper - various options available
* matrix free? - yes/no
* linear algebra backend - default, PETSC (not ready)
* output format - VTK, raw, custom (not ready)


## Interface

There are functions to set each value. Here is an example. Optional arguments are in brackets[].
```
domain(2, grid=UNSTRUCTURED)
solverType(CG)
functionSpace(order=2)
nodeType(LOBATTO)
matrixFree(true)
timeStepper(EULER_IMPLICIT, [0.2])
```