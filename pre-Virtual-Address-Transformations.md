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
    * TBD: more explanation...
    * BRIEF: some high order bit, e.g. bit 63, that is propagated past address computation to some blah blah blah...
    * not just secure pointers - that's just the example that I have my head
    * NOT a non-forgeable bit
* [[Tiled Memory Support]]
    * Memory tiling typically involves swapping bitfields
        * [[Cache line tiling]] swaps bits across the cache line offset boundary
        * [[TLB tiling]] swaps bits across the virtual memory page boundary (typically the finest, eg. 4K)

# Compatibility

    * virtual_address = pointer &  mask
* [[Substitute Pointer Bits under Mask]]
    * virtual_address = (pointer &  mask) | (substitute & ~mask)

[[PAC]] is compatible with some anticipated uses of [[Ignore Pointer Bits under Mask]] and [[Substitute Pointer Bits under Mask]] - e.g. those uses where "Ignore/Substitute Pointer Bits under Mask" are used for data pointers, and PAC for code. Of course, I have wanted to something similar to PAC for data as well. In particular for stack, simple return address validation. (I (Andy Glew) I'm often the worst case for these things.)

[[Secure Pointer Bit]] is compatible with "Ignore/Substitute Pointer Bits under Mask" as long as the masking does not affect the secure pointer bit. This is an argument for supporting masks that look like 011111110...0, rather than only masks that are left contiguous.

To a first order [[Tiled Memory Support]] should not interfere, because tiled memory support only swaps valid address bits. 

