First of all, all credit for the cache simulator library must go to the creators of pycachesim. We have merely created a Julia wrapper for their C backend.

## How to use

Turn on cachesim mode with `cachesim(true)`.
 
Build the cache levels like this. Arguments = (level, sets, ways, line_size, policy). By the way, this example represents the 9th gen. intel core i7 in my laptop.
```
L1 = build_cache_level(1, 32, 8, 64, "LRU");
L2 = build_cache_level(2, 256, 4, 64, "LRU");
L3 = build_cache_level(3, 12288, 16, 64, "LRU");
```
Then assemble the hierarchy like this (note: it is in ascending order) 
```
build_cache([L1, L2, L3]);
```
Finally, use 
```
cachesim_solve(var)
```
instead of the regular `solve(var)`. Note that no solution will be computed, only memory accesses will be simulated.

## Direct library use vs. output file
  
To use the pycachesim C library directly, set `use_lib` in "CachesimOut.jl" to true. You may need to rebuild pycachesim as a shared library and put "backend.so" in the cachesim directory.
 
If `use_lib` is false it will write the access sequence to a binary file "cachesim_output.out". This file can be analyzed with the python script "cachesim_read.py". This is a much slower option and also requires pycachesim to be built anyway, but the sequence can be run on various cache setups without having to regenerate the sequence each time.