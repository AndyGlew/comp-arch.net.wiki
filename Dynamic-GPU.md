I was interested in graphics processing since nineteen eighties, but  prior to ??2000??  PC graphics processing was mostly fixed function, and frankly not very interesting.  I stopped paying attention for a few years. Circa 2005 I realized that, while I had not been paying attention, GPUs had developed a general parallel programming model, loosely called  [[SIMT -  Single Instruction Multiple Threads]]. 

[[TBD: where did SIMT come from?]] <--  Pixar?  Programmable shaders generalized?

Although the  early programmable shaders were essentially  simple parallel programs, one thread per pixel or group of pixels, with no control flow,  it became quickly obvious that this programming model could evolve to be much more general-purpose.

After yet another  project cancellation at Intel  I was permitted to make the following presentation on my thoughts about "dynamic GPUs SIMT"  in public at the UC Berkeley ParLab. Slides: [Glew at Berkeley ParLab GPU-Vector-Lane-Threading 2009-08-27-1.pdf](https://github.com/AndyGlew/comp-arch.net/blob/bd49eae3f3203598d7dcdb86b7ac7bee6432e71b/Glew%20at%20Berkeley%20ParLab%20GPU-Vector-Lane-Threading%202009-08-27-1.pdf)

[[Coherent Threading]]
[[Coherent Vector Lane Threading]]
([[SIMT]],[[DIMT]],[[NIMT]])

Microarchitectures Intermediate Between [[SISD]] and [[MIMD Scalar]] and [[SIMD]]
