## How it works
The weak form expression is input like this: 
```
@weakForm(u, "-a*dot(grad(u), grad(v)) - f*v").
```
 
Then it goes through a process described on the Layers page to arrive at a piece of code.

* When solving in Julia, the result is an expression that is placed in a generated function to be evaluated during the assembly of the linear system.

* When generating for dendro, the code layer will be a file that will be included directly in the feMatrix or feVector elemental matvec function. The linear part of the example is: 
```
// Multiply quadrature matrix
DENDRO_TENSOR_IIAX_APPLY_ELEM(nrp,Q1d,in,imV1);
DENDRO_TENSOR_IAIX_APPLY_ELEM(nrp,Q1d,imV1,imV2);
DENDRO_TENSOR_AIIX_APPLY_ELEM(nrp,Q1d,imV2,out);

// Multiply quadrature weights and geometric factors
for(unsigned int k=0;k<(eleOrder+1);k++){​
    for(unsigned int j=0;j<(eleOrder+1);j++){​
        for(unsigned int i=0;i<(eleOrder+1);i++){​
            out[k*(eleOrder+1)*(eleOrder+1)+j*(eleOrder+1)+i]*=(Jx*Jy*Jz*W1d[i]*W1d[j]*W1d[k]);
        }​
    }​
}​

// Multiply transpose quadrature matrix
DENDRO_TENSOR_IIAX_APPLY_ELEM(nrp,QT1d,out,imV1);
DENDRO_TENSOR_IAIX_APPLY_ELEM(nrp,QT1d,imV1,imV2);
DENDRO_TENSOR_AIIX_APPLY_ELEM(nrp,QT1d,imV2,out);
```

## C++ - Dendro

Use the language macro like so:

`@language(CPP, "filename", "header text")`

There is also an optional way to set parameters:

`dendro(max_depth=6, wavelet_tol = 0.1, partition_tol = 0.3, solve_tol = 1e-6, max_iters = 100);`

Each of these arguments is optional and these values are the defaults if omitted.
For an example see:
https://github.com/paralab/femshop/blob/Interface/interface/Julia/examples/example-poisson3d-dendro.jl
 
The following code files will be generated. Compile using the first four. The rest are included directly.
* [filename].cpp - main file 
* linear_skel.cpp / linear_skel.h - skeleton for the feVector
* bilinear_skel.cpp / bilinear_skel.h - skeleton for the feMatrix
* Genfunction.cpp / Genfunction.h - has functions for BCs, coefficients, etc.
* Config.cpp - has the solver configuration and dendro parameters
* Problem.cpp - has BCs, ICs, and other problem specific info
* Linear.cpp - for computing the linear term (RHS)
* Bilinear.cpp - same for bilinear term (LHS)
* Output.cpp - for generating output

Compile as your would any other dendro example. Note that the last 5 files are included directly.
NOTE: this is a work in progress and constantly changing. It may not look like this currently.
Matlab - HOMG
Use the language macro like so:
@language(MATLAB, "filename", "header text")
That is the only change needed in the user's script. For an example see:
https://github.com/paralab/femshop/blob/Interface/interface/Julia/examples/example-poisson2d-matlab.jl

## ~~Matlab - HOMG~~ (Currently offline)

Since HOMG and FemShop are structured very similarly the generated code follows the Julia code closely. The following code files will be generated.
* [filename].m - main matlab script. Run this to do the computation.
* Config.m - has the solver configuration
* Problem.m - has BCs, ICs, and other problem specific info
* Genfunction.m - has functions for BCs, coefficients, etc.
* Mesh.m - does homg mesh building
* Linear.m - has generated expression for the linear term (RHS)
* Bilinear.m - same for bilinear term (LHS)

It also requires the HOMG package which is in the examples in the repo.