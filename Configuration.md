## Options

These are the configuration options we are considering, but some of them are not yet available. Most can be set, but some have no effect or will result in error messages saying they are not yet implemented. The former are _italic_, the latter ~~strikethrough~~. See the constants page for current possible values.
* dimension - 1,2,3
* _geometry - square, irregular_
* mesh type - unstructured, uniform grid
* solver type - CG, DG, FV, ~~HDG~~
* trial function - legendre polynomials, (no others ready)
* test function - same as trial
* elemental node arrangement - lobatto(LGL), gauss, uniform
* quadrature nodes - same as above
* _p-adaptive? - yes/no_
* basis order - min and max for p-adaptive, min only otherwise
* linearity? - yes/no
* _dt-adaptive? - yes/no_
* time stepper - various options available
* matrix free? - yes/no
* _linear algebra backend - default, PETSC_
* _output format - VTK, raw, custom_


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