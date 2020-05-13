By "Portable ISA" I mean an Instruction Set Architecture that can be implemented on many microarchitectures. Probably with the intent of being implemented by more than one independent company or other organization.

I distinguish 
* a portable ISA used for software distributon
* from an intermediate language used in a compiler tool chain: [HLL] --> IR --> assembly or machine code

RISC-V is an example of a "portable ISA" - portable at a machine code level.  Binary portable, for any of the several versions - RISC-V with 32 bit instructions, with scalar register width (XLEN) of 32 or 64 bits.

Various [[intermediate representations|https://en.wikipedia.org/wiki/Intermediate_representation]] are examples of portable ISAs at a higher level of abstraction.  IR examples include:
* Java bytecodes
   * software is often distributed as Java class files
* Microsoft's CIL (Common Intermediate Language)
   * software can be distributed as [[CLI assemblies|https://en.wikipedia.org/wiki/Assembly_(CLI)]]
