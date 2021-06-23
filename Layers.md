This page briefly describes the process of getting from the user input to generated code.

## Input layer

The PDE input, the essential DSL aspect, is based on writing the expressions as strings with a syntax that tries to be simple and closely match the mathematical form. For FEM, this involves writing the residual weak form of the PDE. This is an example for Poisson's equation where the residual weak form would be -(grad(u), grad(v)) - (f,v) = 0
```
weakForm(u, "-dot(grad(u), grad(v)) - f*v")
```
The first argument is the variable, previously initialized with the `variable` function, which is the unknown to solve for.

The second argument is a string which can be comprised of the following.
* variable symbols
* test symbols
* coefficient symbols
* parameter symbols (see page on coefficients and parameters)
* named operators (ex. `dot` and `grad`)
* `+ - * ./ .^`

## Symbolic layer

The expression from the input layer is parsed into a SymEngine expression. This happens in several steps.
Symbols for variables etc. are replaced by sym_type objects which are basically arrays of symbols depending on the type(scalar,vector,etc.).

```u -> [_u_1]```

Operator symbols are replaced by symbolic operator handles that are functions operating on sym_types.

```dot(grad(u), grad(v)) -> sym_dot_op(sym_grad_op([_u_1]), sym_grad_op([_v_1]))```

The expression is evaluated. Note that it is a Julia expression of SymEngine objects at this point.  The result of evaluation is an array of SymEngine expressions. This applies the sym_operators to the objects.

```dot(grad(u), grad(v)) -> [D1__u_1*D1_v_1 + D2__u_1*D2_v_1 + D3__u_1*D3_v_1]```

The expression is expanded and terms are separated. Each term is then analyzed to determine LHS or RHS(basically, unknown vs. known). The result is two arrays of terms.
```
LHS = [-D1__u_1*D1_v_1, -D2__u_1*D2_v_1, -D3__u_1*D3_v_1]
RHS = [_f_1*v_1]
```

## Code layer

The symbolic term arrays are translated into code depending on solver type and code generation settings. As an example, the direct Julia CG code would go like this:

A term is split into factors. The factors are divided into test/trial/coefficient parts. Using the above example, 

`D1__u_1` -> trial, `D1__v_1` -> test, `_f_1` -> coefficient

Each factor is split into symbol/indices/modifiers components. Modifiers typically represent derivatives.

`D1__u_1` -> symbol=`u`, indices=`[1]`, modifiers=`[D1]`

The code is built by translating each factor in an specific order to build an expression to be evaluated in an elemental assembly loop.

`D1__v_1` -> `TRQ1` (transpose of the derivative quadrature matrix)

`D1__u_1` -> `RQ1` (derivative quadrature matrix)

`_f_1` -> `coef_1_1` (an array of coefficient values at this element's nodes)

The resulting generated code includes things like specifying/computing `RQ1`, `coef_1_1` etc. and finally computing something like:

`-(TRQ1 * diagm(wgdetj) * RQ1)` for one of the bilinear(matrix) terms

`(refel.Q)' * (wgdetj .* (refel.Q * coef_0_1))` for the linear(vector) term

The code is in the form of a Julia expression which is then placed in a generated function that can be evaluated by the solver during assembly.
For Dendro code gen the steps will be similar, but the resulting code will look very different and it will be a string that is inserted in the generated C++ code.