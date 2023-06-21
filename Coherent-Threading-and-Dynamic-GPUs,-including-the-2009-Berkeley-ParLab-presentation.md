* TBD: overall discussion of [Dynamic GPU architecture](https://github.com/AndyGlew/comp-arch.net/wiki/Dynamic-GPU-architecture)
* TBD: [architectures to REDUCE parallelism](https://github.com/AndyGlew/comp-arch.net/wiki/architectures-to-REDUCE-parallelism)

I was interested in graphics processing since nineteen eighties, but  prior to ??2000??  PC graphics processing was mostly fixed function, and frankly not very interesting.  I stopped paying attention for a few years. Circa 2005 I realized that, while I had not been paying attention, GPUs had developed a general parallel programming model, loosely called  [[SIMT -  Single Instruction Multiple Threads]] - which I call [[Coherent Threading]].

[[TBD: where did SIMT come from?]] <--  Pixar?  Programmable shaders generalized?

Although the  early programmable shaders were essentially  simple parallel programs, one thread per pixel or group of pixels, with no control flow,  it became quickly obvious that this programming model could evolve to be much more general-purpose.

After yet another  project cancellation at Intel  I was permitted to make the following presentation on my thoughts about "dynamic GPUs SIMT"  in public at the UC Berkeley ParLab. Slides: [Glew at Berkeley ParLab GPU-Vector-Lane-Threading 2009-08-27-1.pdf](https://github.com/AndyGlew/comp-arch.net/blob/bd49eae3f3203598d7dcdb86b7ac7bee6432e71b/Glew%20at%20Berkeley%20ParLab%20GPU-Vector-Lane-Threading%202009-08-27-1.pdf)

The [[SIMT Programming Model]]

Excerpting blurbs:
* [[Coherent Threading]]
* [[Coherent Vector Lane Threading]]
* ([[SIMT]],[[DIMT]],[[NIMT]])
* Microarchitectures Intermediate Between [[SISD]] and [[MIMD Scalar]] and [[SIMD]]

I was very familiar with  "traditional" time pipeline vectors, e.g. Cray1.   as well as with vector architectures like Convex  that had multiple execution units, e.g.  2-4 adders,  but which still had to iterate those over the entire vector  length.   GPU style SIMT, however, while familiar from the point of view of vector microarchitecture, presented itself to the programmer not as a vector instruction set, but as a set of parallel threads with constraints.

[[SIMT - Single Instruction Multithreaded]]   has a single program counter, and delivers the same instruction to all of a se of vector lanes.  Minor   tweaks  such that each vector lane appears to be executing an independent program.    Most notably, SIMT instruction sets often have IF, THEN, and ENDIF instructions,  which do not actually do control flow, but  which push and pop  what amounts to a vector mask that enables or disables particular vector lanes/threads. It is this manipulation of the lane mask  that  gives the programmer the feeling that each vector lane is an independent  thread of execution.

The original SIMT architectures  only really supported completely independent  vector lane threads.  However, of course programmers want to have cross dependencies.  In the early SIMT architectures with cross dependencies,  a later "iteration" in a lane thread could wait for  an earlier iteration to produce a value.   but deadlock could arise if an earlier iteration  blocked waiting for a value produced by a later iteration.  This  problem had to be solved before the GPU SIMT architecture could be considered general-purpose. [[TBD:  link to SIMT deadlock solutions]].

Once my thick head managed to absorb the fact that GPU SIMT was a different programming model, I naturally said "I can optimize that".  


Natural progression:  [[SIMT -  Single Instruction Multi-Threading]], to [[DIMT - Dual Instruction Multi-Threading]] and [[NIMT - N-Instruction Multi-Threading]].   First, where a single PC  is blocked waiting for the possibly multiple threads  to complete  their single instructions:   switch to  a 2nd or an i=1..Nth PC  to initiate separate instructions.     The alternate PCs could be those obtained by emulating control flow within the SIMT programming model using vector masks.   Or they could be completely separate independent threads of control.  The former  capable of using vector lanes that  were not in use.  latter requiring pipelining to handle such  Lane conflicts.


More blurbs, examples of microarchitecture techniques that might be used to improve SIMT...NIMT:
*  wasted execution bandwidth because  predication used to emulate control flow in SIMT
*  why not a loop buffer at each lane?
* "Rejiggering" threads between cycles of a multi-cycle Warp
*  SIMT dispatch during idle I-fetch  while time pipelined vectors are busy
* Rebalancing Threads between Warps
**  2023:  as far as I know migrating threads between warps  has not been done in any real machine
* [[Data Pattern Dependent Power Optimization with Time Pipelined Vectors]]
* [[SIMT vector lane threading and lockstep]]  or enterprise-level reliability





