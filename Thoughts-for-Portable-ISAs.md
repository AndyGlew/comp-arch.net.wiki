By "Portable ISA" I mean an Instruction Set Architecture that can be implemented on many microarchitectures. Probably with the intent of being implemented by more than one independent company or other organization.

I distinguish 
* a portable ISA used for software distribution
* from an intermediate language used in a compiler tool chain: [[HLL]] --> IR --> assembly or machine code

# [[Portable ISA versus Virtual Machines]]

My term "Portable ISA" is associated with, and can mostly be considered a subset of, a [[software virtual machine]]. 

Unlike a [[hardware virtual machine]], a software virtual machine is not intended for hardware implementation, but comprises a definition of operations such that a program, written in a portable instruction set, in an appropriate software distribution format, can be implemented on top of actual hardware - typical multiple instances of actual hardware, with different instruction sets, and often on top of multiple operating systems.
Such a software virtual machine includes system service calls, 
which are mapped to appropriate libraries and system calls on the target system.

Software virtual machines are typically implemented by interpretation or compilation (static and/or dynamic/JIT)
to the target environment.

The software that is interpreted or translated may be coded in one or more Portable ISAs.

I.e. multiple ISAs, both portable and non-portable, may target the same virtual machine.  
Conversely, the same Portable ISA may target multiple software virtual machines.
(Just as any given hardware ISA may support multiple operating systems.)

I.e. virtual machine = Portable ISA + System Service Architecture. Distribution formats may be included.










# Examples of Portable ISAs

RISC-V is an example of a "portable ISA" - portable at a machine code level.  Binary portable, for any of the several versions - RISC-V with 32 bit instructions, with scalar register width (XLEN) of 32 or 64 bits.

Various [[intermediate representations|https://en.wikipedia.org/wiki/Intermediate_representation]] are examples of portable ISAs at a higher level of abstraction.  IR examples include:
* Java bytecodes
   * software is often distributed as Java class files
* Microsoft's CIL (Common Intermediate Language)
   * software can be distributed as [[CLI assemblies|https://en.wikipedia.org/wiki/Assembly_(CLI)]]
* UCSD p-code (and other [[p-code machines|https://en.wikipedia.org/wiki/P-code_machine]]
   * p-code == [[portable code machine|https://en.wikipedia.org/wiki/P-code_machine]], almost exactly what I mean by [[Portable ISA]]
    * p-code machines 
