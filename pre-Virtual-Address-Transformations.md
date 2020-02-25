"[[pre-Virtual Address Transformations]]" are transformations that are made to pointers or other stages in memory address formation, before the virtual address is mapped to physical address, typically by TLBs and page tables. Typically such pre-Virtual Address Transformations _could_ be made by software, e.g. by compiler or programmer inserting instructions to mask out or in various parts of the user specified address, whereas [[post-Virtual Address Transformations]] may require privilege to be effective. (E.g. a user is not allowed to specify a physical address directly.)

This page is inspired by RISC-V's interest in <A href="../../Ri5-stuff/wiki/in-band-tagging-pointers">in band tagging of pointers</A>, along the lines of [[TBI]] and ARM [[MTE]].  Especially since the RISC-V proposal is not just pointer tags, but is also substition of address bits, suitable for sandboxing.

This page will briefly list several [[pre-Virtual Address Transformations]] - not just [[Ignore Pointer Bits under Mask]] and/or [[Substitute Pointer Bits under Mask]], but also others.

[[pre-Virtual Address Transformations]] include
* [[Ignore Pointer Bits under Mask]]
    * virtual_address = pointer &  mask
* [[Substitute Pointer Bits under Mask]]
    * virtual_address = (pointer &  mask) | (substitute & ~mask)
* [[PAC]] - using upper bits of a pointer as authentication or checksums
* [[Secure Pointer Bit]]
    * makes it possible to eliminate memory tags for capability architectures, with reasonable performance
* [[Tiled Memory Support]]
    * Memory tiling typically involves swapping bitfields
        * [[Cache line tiling]] swaps bits across the cache line offset boundary
        * [[TLB tiling]] swaps bits across the virtual memory page boundary (typically the finest, eg. 4K)


