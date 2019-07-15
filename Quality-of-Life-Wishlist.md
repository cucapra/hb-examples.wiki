Here are some ideas for improvements to the HB infrastructure that would improve the quality of life for programmers writing software at a larger scale than an individual test case.

- Things that would make the build system more convenient:
    - A more self-contained Makefile for defining `CFLAGS` and `CC` and such in the way that you need them for RISC-V compilation. And preferably one that doesn't do any needless `$(warning ...)` stuff.
    - A way for the manycore library to build a single, self-contained static library (`*.a`) containing everything that needs to be linked to create an HB executable. Currently, we need to link with `crt.o` as well as `$BSG_MANYCORE_LIB_OBJS`.
- Header files that actually work out of the box on other systems, including macOS, for convenient local development. Even if we can't compile things locally to RISC-V, being able to compile them just to check types and such would be good.
- A less confusing way to set up `bsg_tile_group_barrier`, which needs to be used for _every_ kernel to signal completion (?).
- Avoid the need to define `bsg_tiles_X` and `bsg_tiles_Y` at device-code compile time. Also `bsg_group_size` (not exactly sure what this is).
- A more conventional `printf` mechanism. Currently, printing too many characters can cause a FIFO hardware overflow (https://github.com/bespoke-silicon-group/bsg_f1/issues/338). 
- Dynamic checking (in a debug mode or similar?) that `bsg_remote_{load/store}` are not called with non-word-aligned pointers, since this indicates programmer error. 