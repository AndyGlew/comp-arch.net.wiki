ISC-V is an example of a "portable ISA" - portable at a machine code level.  Binary portable, for any of the several versions - RISC-V with 32 bit instructions, with scalar register width (XLEN) of 32 or 64 bits.

Java byte codes and the many other examples of stack based software virtual machines, are examples of portable ISAs at a high level.

GPU intermediate languages s are portable ISAs in the sense that they target multiple microarchitectures
* although examples such as [[Nvidia PTX|https://www.nvidia.com/content/CUDA-ptx_isa_1.4.pdf]] are mostly company specific.
* The Khronos foundation's [[SPIR (Software Portable Intermediate Representation|https://en.wikipedia.org/wiki/Standard_Portable_Intermediate_Representation]] 
allows device-independent "binary" software distribution for OpenCL applications.


Various [[intermediate representations|https://en.wikipedia.org/wiki/Intermediate_representation]] are examples of portable ISAs at a higher level of abstraction.  IR examples include:
* Java bytecodes
   * software is often distributed as Java class files
* Microsoft's CIL (Common Intermediate Language)
   * software can be distributed as [[CLI assemblies|https://en.wikipedia.org/wiki/Assembly_(CLI)]]
* UCSD p-code (and other [[p-code machines|https://en.wikipedia.org/wiki/P-code_machine]]
   * p-code == [[portable code machine|https://en.wikipedia.org/wiki/P-code_machine]], almost exactly what I mean by [[Portable ISA]]
    * p-code machines 
