### What is an operator in Femshop?

**It's a function that takes one or more arrays of SymEngine Basic objects and returns one array of SymEngine Basic objects.** Note that they are always arrays, even for scalars, to keep things consistent. The function can do anything you wish as long as that condition is met.

### What is it for?

When writing expressions for weak forms or parameters there need to be symbolic operators, for example grad, dot, curl, inner, etc. When converting from input to the symbolic layer these will operate on symbolic entities that are represented by arrays of symbols, including variables, test functions, coefficients, etc. If that's unclear, sorry. Just keep reading.

There is a collection of basic operators built in that can be found in the file "basic_ops.jl", but a user may want to define a custom operator to do something specific. It is simple to add one or a collection of custom operators.

## Adding one op

1. Write your function in the Julia script. For example,
```
function some_silly_op(a)
    return [a[1], a[1], a[1]];
end
```
2. Choose a name and use this macro:

`@customOperator(silly, some_silly_op)`

3. Use it in an expression

`dot( silly(u), grad(v)) - f*v`

## Adding a set of ops

1. Write a whole set of functions in a .jl file. At the end of the file add two lists, the names(symbols) and function handles. They need to be called _names and _handles. Using the above silly example,
```
function some_silly_op(a)
    return [a[1], a[1], a[1]];
end
 
_names = [:silly];
_handles = [some_silly_op];
```
Also, in this file global things can be created such as a global symbolic metric. But it is only global in the scope of the SymbolicParser module, in other words, only for the symbolic layer generation. Simply use the `global` attribute.
```
global metric = build_metric_function_in_this_file();
global inv_metric = inv(metric);
```