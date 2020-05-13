By [[Portable ISA]] I mean an Instruction Set Architecture that can be implemented on many microarchitectures. Probably with the intent of being implemented by more than one independent company or other organization.

I distinguish 
* a portable ISA used for software distribution
* from an intermediate language used in a compiler tool chain: [[HLL]] --> IR --> assembly or machine code

# [[Portable ISAs versus Virtual Machines]]

Here briefly, for more see [Portable ISAs versus Virtual Machines]].

My term "Portable ISA" is associated with, and can mostly be considered a subset of, a [[software virtual machine]],
which provides the system services, such as system calls, privilege domains, threads/processes/processors, and (sometimes) exceptions and interrupts and other forms of communication.

I.e. virtual machine = Portable ISA + System Service Architecture. Distribution formats may be included.

# [[Examples of Portable ISAs]]

Here briefly, see [[Examples of Portable ISAs]] for more.

RISC-V is an example of a "portable ISA" - portable at a machine code level.  Binary portable, for any of the several versions - RISC-V with 32 bit instructions, with scalar register width (XLEN) of 32 or 64 bits.

Java byte codes and the many other examples of stack based software virtual machines, are examples of portable ISAs at a high level.

GPU intermediate languages s are portable ISAs in the sense that they target multiple microarchitectures - although examples such as [[Nvidia PTX|https://www.nvidia.com/content/CUDA-ptx_isa_1.4.pdf]] are mostly company specific.



Various [[intermediate representations|https://en.wikipedia.org/wiki/Intermediate_representation]] are examples of portable ISAs at a higher level of abstraction.  IR examples include:
* Java bytecodes
   * software is often distributed as Java class files
* Microsoft's CIL (Common Intermediate Language)
   * software can be distributed as [[CLI assemblies|https://en.wikipedia.org/wiki/Assembly_(CLI)]]
* UCSD p-code (and other [[p-code machines|https://en.wikipedia.org/wiki/P-code_machine]]
   * p-code == [[portable code machine|https://en.wikipedia.org/wiki/P-code_machine]], almost exactly what I mean by [[Portable ISA]]
    * p-code machines 
