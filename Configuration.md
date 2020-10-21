## Options

**Note: This is volatile and will change as things progress.**
These are the configuration options we are considering, but many of them are not yet available. Most can be set, but some have no effect or will result in error messages saying they are not yet implemented. The former are _italic_, the latter ~~strikethrough~~. See the constants page for current possible values.
* dimension - 1,2,3,4
* _geometry - square, irregular_
* _mesh type - unstructured, grid, tree_
* solver type - CG, ~~DG, HDG~~
* trial function - legendre polynomials, (no others ready)
* test function - same as trial
* elemental node arrangement - lobatto, gauss, uniform
* quadrature nodes - same as above
* _p-adaptive? - yes/no_
* basis order - min and max for p-adaptive, min only otherwise
* linearity? - yes/no
* _dt-adaptive? - yes/no_
* time stepper - Euler implicit/explicit, CN, ~~RK4, LSRK4~~
* matrix free? - yes/no
* _linear algebra backend - default, PETSC_
* _output format - VTK, raw, custom_


## Interface

Everything is set through macros. Here is an example. Optional arguments are in brackets[].
```
@domain(2, [SQUARE, UNSTRUCTURED])   # dimension, geometry, decomposition
@solver(CG)                          # DG, CG, etc.
@functionSpace(LEGENDRE, 2)          # basis function, polynomial order
@nodes(LOBATTO)                      # elemental node arrangement
@stepper(EULER_IMPLICIT, [0.2])      # time stepper (optional second arg is CFL#)
```