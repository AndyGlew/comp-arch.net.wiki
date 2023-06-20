I was interested in graphics processing since nineteen eighties, but  prior to ??2000??  PC graphics processing was mostly fixed function, and frankly not very interesting.  I stopped paying attention for a few years. Circa 2005 I realized that, while I had not been paying attention, GPUs had developed a general parallel programming model, loosely called  [[SIMT -  Single Instruction Multiple Threads]]. 

[[TBD: where did SIMT come from?]] <--  Pixar?  Programmable shaders generalized?

Although the  early programmable shaders were essentially  simple parallel programs, one thread per pixel or group of pixels, with no control flow,  it became quickly obvious that this programming model could evolve to be much more general-purpose.

After yet another  project cancellation at Intel  I was permitted to make the following presentation on my thoughts about "dynamic GPUs SIMT"  in public at the UC Berkeley ParLab

Glew at Berkeley ParLab GPU-Vector-Lane-Threading 2009-08-27-1.pdf

https://github.com/AndyGlew/comp-arch.net/commit/bd49eae3f3203598d7dcdb86b7ac7bee6432e71b#diff-93de30a057659c5c51a4b8fc5a5ca2037ca1feb6ad4d34a5872a65fc1307951b
