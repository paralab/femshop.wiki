There are simple mesh creators for building uniform quad or hex meshes on square domains. They are useful for testing out ideas, but fairly limited.

## Usage

Each of the following generates a uniform grid on a unit square domain. The number(second argument) is the number of elements in each direction.
It also builds the full grid of nodal DOFs, the local to global map for elemental nodes, surface normals, and the list of boundary nodes.

```
1D
@mesh(LINEMESH, N)    # Has N elements
2D
@mesh(QUADMESH, N)    # Has N*N elements
3D
@mesh(HEXMESH, N)     # Has N*N*N elements
```
## Optional arguments

### BIDs

The built in simple meshes can have various boundary configurations. The usage is not obvious, so it's described here.
There is an optional third argument for the `@mesh` macro, which is the number of BIDs to use. The default value is 1. Here's an example that builds a 1d line mesh with 20 elements and 2 BIDs. See below for a description of possible BID configurations.

`@mesh(LINEMESH, 20, 2)`

When using this, it is important to separately specify BCs for each BID like so.
```
@boundary(u, 1, DIRICHLET, "sin(t)")
@boundary(u, 2, DIRICHLET, 0)
```
### Interval

There is also an optional fourth argument to specify an interval. Note that when using this it must be a fourth argument, so the number of BIDs must also be passed as a third argument.
It is a two-element array specifying the min and max for the interval. The default is [0,1]. It will be applied to each dimension equally. The following example sets the domain interval to be from x=1.5 to 4.

`@mesh(LINEMESH, 20, 1, [1.5, 4])`

## BID configurations

### LINEMESH
The following third parameters correspond to these configurations.
1. Both ends have BID=1
2. x=0 has BID=1, x=1 has BID-2

### QUADMESH
1. All sides have BID=1
2. x=0,1 have BID=1, y=0,1 have BID=2
3. x=0 has BID=1, x=1 has BID=2, others have BID=3
4. x=0 has 1, x=1 has 2, y=0 has 3, y=1 has 4

### HEXMESH
1. all sides have BID=1
2. x=0 has BID=1, all others are BID=2
3. x=0,1 have BID=1, y=0,1 have BID=2, z=0,1 have BID=3
4. x=0 has 1, x=1 has 2, y=0,1 has 3, z=0,1 has 4
5. x=0 has 1, x=1 has 2, y=0 has 3, y=1 has 4, z=0,1 has 5
6. x=0 has 1, x=1 has 2, y=0 has 3, y=1 has 4, z=0 has 5, z=1 has 6
