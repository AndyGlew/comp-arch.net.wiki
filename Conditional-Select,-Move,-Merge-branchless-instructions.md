It is often desirable to provide instructions that eliminate branches.

# Terminology

## BRIEF RECOMMENDATIONS

Scalar two-way select:
* SELECT: rd = rc ? rs1 : rs0
* CSEL: ...

Vector element by element 2-way select
* VSEL:  vd.[i] := vcond.[i] ? vs1.[i] : vs0.[i]

I prefer to use the terms CMOV and VMERGE for the source destroying version
* CMOV: rd = rc ? rs : rd
* VMERGE:  vd.[i] := vcond.[i] ? vs.[i] : vd.[i]
but not everybody agrees with me.

I recommend that there always be a .<cond> attached to these mnemonics. Even if you think there's only two possibilities now, it is pretty common for people to add more possibilities later, especially if the conditions live in multibit elements, not just in a single bit of a mask.

I prefer to think about an element size .<esz> being associated with the condition for vector versions. For SIMD packed vectors it is especially convenient if the element size is the size of what is being selected. 

This gives us

* [XV]SEL.<esz>.<cond>  dst.esz[i] := cond.[i] ? src1.esz[i] : src0.esz[i]

Where I am using X for scalar and V for vector, loosely inspired by RISC-V. I am also using my [[compact notation for packed vectors]]

Observation: if the element size is equal to one than this is equal to a bit by bit selection, even if it is done in a scalar register. Which some folks call CMIX.

~~~
    XSEL.esz=1 rd, rC, rs0, rs1
        rd := (rC & rs1) | (~rv & rs0)
~~~ 


This page also talks about 
* vector register gather operations, a.k.a. lookup table operations (LUTs), a.k.a. vector indexed permutations with replication.
* Conditional memory operations, both fullwidth and under mask, e.g. load/store bytes under mask



## SELECT = nondestructive Boolean condition?

I tend to use "SELECT" when selecting one of two operands based on a condition.

E.g. scalar form:
~~~
     CSEL dest := IF condition THEN src0 ELSE src1
~~~

Note that the condition could be in a register or could be in condition codes. In either case, there may be multiple types of conditions:
~~~
     Condition = test value in a register 
          CSEL.LT dest := IF src3 < 0 THEN src0 ELSE src1
     Condition = test bits in condition codes/flags registers
          CSEL.LT dest := IF flags.N  THEN src0 ELSE src1
~~~

## Where and what the conditions?
Many instruction set proposals argue about exactly what conditions should be tested. Especially those the test register values.
* zero / nonzero
  * requires ORing all bits
  * C compatible
* most significant bit / sign bit
  * essentially a <0 test, assuming the operand is signed
  * single bit
* least significant bit
  * i.e. parity
  * single bit
* all 0s / all 1s
  * multi-bit
  * "compatible" with [[AND-ANDNOT-OR implementations of conditional select]]

Such discussions often are circular: 
* they might start off with the C compatible Z/NZ form
* try to save hardware by going to one of the single bit forms
* imagine that possibly they should define more than one form:
   * the abbreviations Z/NZ, LEZ/GTZ, LTZ/GEZ apply to both register and flag conditions
   * symmetry requires that only Z/LEZ/LTZ be implemented, the other forms can swap register operands
   * although destructive selects, which I prefer to call moves, need all conditions
* occasionally but rarely consider definitions that look at different data widths 8/16/32/64 bits
* realize they are instruction encoding challenged if they have 16 or 32 bit instructions
* decide that they're only going to implement one 
   * decide that they don't need to have different mnemonics like CSEL.Z/NZ or CSEL.LT0/GE0 since there is only one form, so they will just call it CSEL
but eventually somebody makes a good enough case for one of the alternate selection conditions, so then you end up with one class of condition being "naked" CSEL, and the others indicated by different mnemonics. 
~~~
    CSEL rd := IF rs3 != 0 THEN rs1 ELSE rs2

    CSEL.LTZ rd := IF rs3.msb THEN rs1 ELSE rs2
    CSEL.LEZ rd := IF rs3.msb THEN rs1 ELSE rs2
~~~

GLEW OPINION: plan for this. Even if you choose only one form of condition, making the assembly mnemonic work if other conditions are added. E.g. don't say CSEL, say instead CSEL.Z/NZ (Z/NZ syntactical sugar for reversing the operands). 

The best you can hope for is that the conditions are indicated by modifiers on the original opcode. Unfortunately, that's my style, whereas many companies just concatenate letters like CSEL, CSELLZ, CSELGZ. CSELZ not to be confused with CSELLZ.



(I often wonder how many bugs in programs have been created by assembly mnemonics that look excessively similar and confusing.)



## CMOV - conditional move

I prefer to use CMOV for conditional that destroy a source/destination operand. One might be forced to do this because of instruction encoding format, e.g. x86 CMOV

~~~
    CMOV.cond:   rd := IF cond(rsC) THEN rs0 ELSE rs1
~~~

## Conditional Memory Access

### Full Width Conditional Memory Accesses

First, ordinary loads and stores of the full size 8/16/32/... bits

[[WLOG]] I will assume that the value to be tested for the condition is in a register RC. This design obviously applies to condition code/flags as well:

Conditional load (fullwidth)
~~~
    CLOAD.cond.size rd, rC, ..address..
        IF cond(rC) THEN rd := load.size M[ address ]
~~~

Conditional store (fullwidth)
~~~
    CSTORE rC, rV, ..address..
       IF cond(rC) THEN store.size M[ address ] := rV
~~~

It is nice to have the normal addressing modes, which might be [reg+imm] or [reg+reg<<scale] even [reg+reg<<scale+imm]. That a straight substitution. However, there may not be enough instruction encodings to support this, e.g. in RISC instruction set with 32-bit wide instructions. Therefore, compromises may be made on the addressing modes, e.g. allowing only register indirect [reg]. Unfortunately, experiences shown that often limiting the addressing modes eats up much of the benefit of having the conditional memory accesses the first place because it requires extra instructions to compute the [reg] address.

### Store/Load Bytes Under Mask

Verbosely: STORE_BYTES_UNDER_MASK, LOAD_BYTES_UNDER_MASK

More compact mnemonics: SBM.size.cond, LBM.size.cond


Conditional memory accesses may not be fullwidth. E.g. the condition might specify which parts of the register value should be stored to memory. Typically, that's bytes (although in vector ISAs it might be whatever the element width is; even in SIMD packed vector ISAs, to avoid having to do funky conversions).

This is most useful for stores, if the memory subsystem supports writing bytes under mask as bus transactions. Not all buses do. It used to be quite common to allow arbitrary byte masks for graphics systems, but as pixel sizes have increased, it is become less common.  It is more common for buses to support left and write prefix masks for misaligned data, e.g. 1111, 0111, 0011, 0001, 1000, 1100, 1110, possibly 0110, but not 0000 and not discontiguous bits like 0101.

~~~
    STORE_BYTES_MASK.size rM, rV, ..address..
       FOR j FROM 0 to nbytes(size) 
          IF cond(rM.byte[j]) THEN store.byte M[ address ] := rV.byte[j]
~~~
Noting, however, that it might be required to observe all of the bytes being modified together atomically. If the bus supports it.

Note cond(rM.byte[j]).  The usual issues about defining conditions could apply to the parts is here. In fact, it could be STORE_BYTES_MASK.cond.size, except that a 32-bit RISC ISA is probably already instruction encoding space challenged.

What about conditional loads under mask?  

It is unlikely that the mask is useful dealing with ordinary memory, and as for MMIO devices, only evil/creative I/O device designers might very well use the byte mask as extra information. (Ag: I designed such a device once.)

Therefore, we might restrict ourselves to fullwidth loads, but the masks might only be interpreted as determining which bytes of the destination should be modified. In other words, a conditional load of bytes under mask might be considered to be a conditional load followed by a conditional move of bytes under mask.

~~~
    LOAD_BYTES_UNDER_MASK.size rM, rV, ..address..
       tmp := load.size M[addr]
       FOR j FROM 0 to nbytes(size) 
          IF cond(rM.byte[j]) THEN rd.byte := tmp.byte[i]
~~~

The form above always does the load. But it might be nice not to do the load at all - allowing the LOAD_BYTES_UNDER_MASK to be used for fullwidth conditional load CLOAD by appropriate manipulation of the mask, rM, to either all do or all not do. 

WLOG the example uses the NZ nonzero condition
~~~
    CLBM.NZ.size rM,rV, address
    CLOAD_BYTES_UNDER_MASK.NZ.size rM, rV, ..address..
       IF rV == 0 
       THEN do nothing
       ELSE
          tmp := load.size M[addr]
          FOR j FROM 0 to nbytes(size) 
             IF 0 != rM.byte[j] THEN rd.byte := tmp.byte[i]
~~~


## Vector conditional select instructions

In vectors, the usual question arises as to where to where the conditions come from: a vector mask, or a data register whose elements are multibit. A vector mask usually only has a single bit per element (although some machines have vector condition codes, one set per element). Multibit vector elements have the usual issues of exactly what sort of condition is tested: Z/NZ, LTZ/GEZ, LEZ/GTZ, lsb, ...

Given the condition, the pseudocode is "obvious"
~~~
    VSEL vd, vcond, vs0, vs1
       vd.elem[i] := IF cond.elem[i]  THEN vs0.elem[i] ELSE vs1.elem[i] 
~~~

Q: what should this be called? 

* VSEL (short for VSELECT), analogous to SELECT / CZSEL?
   * I.e. vector element by element select based on a vector mask or a condition applied to another operand.
* VMERGE
   * RISC-V vector instruction set, apparently also Cray

GLEW OPINION: I prefer VSEL for the non-source destroying version, and prefer to use VMERGE for a source destroying version, which you might be forced to do because of instruction encoding limitations 

~~~
    VMERGE vd, vcond, vs
       vd.elem[i] := IF cond.elem[i]  THEN vs.elem[i] ELSE unchanged 
~~~

But that's just a personal, stylistic, choice.

## Non-binary selections

Some instruction sets support non-binary selections.

E.g. if you have quite a large number of input operands  RS0..RS_n-1
~~~
    multiway select rd,rindx,rs0...rsN
    rd := IF rindx == 0 THEN rs0
          ELSIF rindx == 1 THEN rs1 
          ...
          ELSIF rindx == N then rsN
          ELSE 0 /*or some other default*/ 
~~~

I'm not actually aware of anybody who supports an instruction like this very large number of such selection operands.

More typically, the selection is done over one or two vector operands (albeit possibly SIMD packed vectors).

This instruction might be called a register to register gather, or a lookup table instruction.
(TBD link to RISC-V cryptography working group discussion of LUT instructions).
It might be called a vector permute, with replications.

This instruction might have only a single index and a single data register
~~~
    VRGATHER rd,rindx,rs
       rd.[i] := rs.[ [rindx.[i] ] 
~~~

However, it is convenient to have two data registers that are going to be permuted, for operations such as bitblit's where you might be combining data that spans a cache line or vector register boundary
~~~
    VRGATHER2 rd,rindx,rs0,rs1
       rd.[i] := concat(rs0,rs1).[rindx.[i] ] 
~~~

(TBD: MIPS SIMD Architecture.)

However, such indexed access to a vector register crosses lane boundaries, in both spatial and temporal implementations. It's a nice operation to have, but element by element selection is a lot cheaper in terms of hardware.







# Examples


## PHI database operators
Classically, compiler dataflow analysis often calls these operators PHI operators. (Actually, that's not quite true: PHI operators may be used to merge values from different if paths to facilitate analysis when paths converge.)

## x86 CMOV conditional move
Intel x86 has the CMOV conditional move instruction. Condition in the x86 flags, source/dest. I would've liked to make it a true select operation, but that's not a standard x86 instruction format.
~~~
   CMOV.cond RD, RS
      IF eflags.cond THEN RD := RS
      ELSE RD is left unchanged
~~~
Standard x86 instructions have a modR/M operand - an operand that can either be a register or a memory location. X86 CMOV from memory is an unconditional load followed by a conditional register move.
~~~
   CMOV.cond RD, mem
      tmp := load( mem )
      IF eflags.cond THEN RD := RS
      ELSE RD is left unchanged
~~~
I would've liked to make the load conditional. However, implementation constraints prevented that in P6. When I first defined CMOV I only defined the register to register form, in the hope that a subsequent implementation could implement a true conditional load. However, it turned out that benchmarks benefited by having the reg,mem form, even with an unconditional load. This is yet another example of aspirations of architectural elegance compromising with reality.






