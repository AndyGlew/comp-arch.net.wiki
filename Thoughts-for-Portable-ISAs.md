By [[Portable ISA]] I mean an Instruction Set Architecture that can be implemented on many microarchitectures. Probably with the intent of being implemented by more than one independent company or other organization.

I distinguish 
* a portable ISA used for software distribution
* from an intermediate language used in a compiler tool chain: [[HLL]] --> IR --> assembly or machine code

# Background
## [[Portable ISAs versus Virtual Machines]]

Here briefly, for more see [Portable ISAs versus Virtual Machines]].

My term "Portable ISA" is associated with, and can mostly be considered a subset of, a [[software virtual machine]],
which provides the system services, such as system calls, privilege domains, threads/processes/processors, and (sometimes) exceptions and interrupts and other forms of communication.

I.e. virtual machine = Portable ISA + System Service Architecture. Distribution formats may be included.

## [[Examples of Portable ISAs]]

Here briefly, see [[Examples of Portable ISAs]] for more.

RISC-V is an example of a "portable ISA" - portable at a machine code level.  Binary portable, for any of the several versions - RISC-V with 32 bit instructions, with scalar register width (XLEN) of 32 or 64 bits.

Java byte codes and the many other examples of stack based software virtual machines, are examples of portable ISAs at a high level.

GPU intermediate languages are portable ISAs in the sense that they target multiple microarchitectures. Some are company specific, some are intended to be portable across many hardware vendors.

# Thoughts about Portable ISA design

Enough preliminaries.  I might as well admit that these thoughts are largely inspired by what I perceive to be weaknesses in RISC-V.

RISC-V could be used as a portable ISA.  However, IMHO RISC-V is handicapped by the tradeoffs inevitably associated with trying to encode a large number of desired operations into a small number of instruction bits - typically 32-bit instructions, with 3 or 4 input registers, and 1 output register.  Although RISC-V variants with 64-bit and 128-but long instructions are anticipated, AFAIK machines that support such wide instruction widths will also be required to support the original, legacy, 32-bit wide instructions.

It might be better for a portable ISA to be defined in a format that was not so constrained by instruction width.
* either variable length binary, or textual
However, it also makes sense to define a limited number of _projections_ from the unconstrained (fixed width) ISA to particular machine code representations.
* e.g. 32-bit fixed length instructions - classic RISC, 2 src + 1 dest
* e.g. fixed width 128-bit instructions (suitable for GPUs)
* e.g. variable length instructions - e.g, n*16-bit instructions.
More generally, a particular embedded system may define a machine code representation that includes only the instructions it requires, possibly reducing code size by  omitting representations of unused instructions. Or... by representing the larger space of instructions in a standard wide format, say 64 or 128-bits, while also representing the most frequently used instructions in a shorter variable length format, optimized for code size, both static and dynamic.

I will assume a register based ISA, not stack based or memory based. Since most modern machines are register based.

"Register" => storage for a given number of bits.  Distinct from memory.  Typically not shared. Typically not indirectly addressed.

The unconstrained ISA may support an arbitrary number of registers.  Installing such code would require a step to map this arbitrary number of registers to a small fixed number of registers.

One of the first and most obvious constraints would be to use only a small number of registers.  E.g. 32 for a classic 32-bit RISC instantiation, 16 for compact code, 128 for GPU style code.  

## Separate or Combined Register Files for different Data Types

Further constrain: unified or typed register files - e.g. separate integer and floating point, address or data, or not.  

Note: the unified or typed register constraint is separate from the instruction width and encoding.  The latter defines the field widths that specify a register - but is agnostic wrt whether they are in a unified register file or separate.  Optimized code obviously cares.

A machine code instruction format is mostly agnostic wrt separate or unified register files... EXCEPT for transfers between such register files.  The unconstrained ISA should contain (pseudo-)instructions to effect such transfers between typed register file typesif the projection includes separate register files.  Particular implementations may implement these transfers, force them to go through memory, and/or type punting, by overlaying different types on the same register.  These transfers between register file types should also include transformations such as widening (sign or zero extending), narrowing (scalaing and rounding, with saturation or wrap).

## RF separatuion vs overklap

Issues such as whether 64-bit FP is overlaid as pairs of 32-bit FP, vs 32-bit FP occupying the low bits of 654

Wide data types such as vectors typically are viewed such separately from narrow data types such as scalars. Such separation must be supported - IMHO it is more important than int/FP type separation.

But there is a certain elegance in the "Zilog style" of overlapped register file representations:

* E.g. 32 32-bit registers overlaid on the low 16 64-bit registers
* E.gh. 32 64-bit registers overlaid on the lowest 128-bit registers
    * => 32 32-bit registers overlaod on the low 16m 128-bit registers
and so on for whatever register widths are desired.  VLEN in RISC-V parlance.
IMHO 512 bit and 2K bits are reasonable assumptions.

# Side Effects

I have seen too many examples where the RISC constraint of only writing a single 32 or 64 (or 128 or 512) bit destination is overly constraining, leading to inefficient code.

Worse - IMHO it is important to encourage checks for integer overflow, etc.  But determining whether an integer overflow has occurred for arbitrary code takes a lot of instructions.

The unconstrained instruction set should support operations that write multiple logical registers
* e.g. swap r1 :=: r2, or arbitrary permutations of instructions
   * which may be mapped to register to register moves, or register renaming operations
* e.g. widening operations, 
  * such as 2x-widening multiplication, (Rhi,Rlo) := Ra * Rb, 
  * or 4x widening multiply accumlate (R3..R0) += Ra * Rb 
although in the completely unconstrained representation, each register might be considered to have a variable number of bits.

The standard RISC argument that condition code side effects impede high performance implementations or out-of-order execution is not true in general - some of the highest performance microarchitectures support condition codes.  However, it is important that such condition codes be all-or-nothing, written onto rather than into, not-partially written or merged with previous values.

The unconstrained portable ISA should support such condition code side effects, 
* e.g. (CCd,Rd) := ADD Ra + Rb , where width(Rd) = width(Ra) = width(Rb)
There can be multiple condition codes in general.  Usually separate, possible overlaid on integer registers.
Possibly associated with any particular register
* e.g. Rd := ADD Ra + Rb , where width(Rd) = width(Ra) = width(Rb)
    * with predicates like unsigned_overflow(Rd) and signed_overflow(Rd)
    * with definitions of the state required

For integer operations, such condition codes should include signed and unsigned overflow, which otherwise cannot be easily computed from the same-width output.  There is little value in providing condition codes in the unconstrained portable ISA for predicates such as negative or zero or parity, since those can be easily determined from the result.  I.e. of the traditional CONZ condition codes (C=carry (aka unsigned overflow), O=signed overflow, N=negative, Z=zero)) only CO need be provided. NZ can be computed, as long as the ISA contains instructions such as "BLT branch if register is negative"

However, I suspect that an important projection to machine code will have all 4 CONZ condition codes. Particularly compacted variable length instructions with reduced register count.

Unconstrained => multiple condition codes, and/or associated per register.  Constrained => usually only one set of condition codes.  Possibly a SetCC bit, although that wastes encoding space for compact 16 or 32 bit instruction widths, and might be reserved for 64 or 128 bit ISA projections.

However, non-condition code implementations are also common.  Therefore the portable unconstrained ISA should provide separate instructions to compute one or more of the condition codes:
    e.g.   Rd := low32_bits( Ra + Rb )
           Rcc := signed_overflow( Ra + Rb )
    e.g.   Rd := low32_bits( Ra << shamt )
           Rcc := or_reduce( bits_shifted_out_32( Ra << shamt ) )

Side effect condition codes can be mapped to these separate instructions, or vice versa.  
Particular machine-code implementations will provide one or the other, and require appropriate optimizations.

Similar considerations apply to vector condition codes: ideally there would be a set of CO(NZ) per vector element.

For packed SIMD RF representations - fixed number of bits, variable number of elements - this implies a variable number of condition codes - condition codes packed corresponding to the different packed fields.  If 4-bit CONZ, this suggests 4-bits as the narrowest element width. 2-bits for CO.  1 bit if the type of condition is specified as part of the operation (only in the unconstrained or least constrained projections such as 128-bit).

## Vector masks/flags and condition codes

Vector masks/flags are one of the standard issues in vector ISA design:  flag granularity (e.g. one set of flags per 32-bits?) , how many flag bits per vector element? overlaid or separate, if separate how many flag registers?

The considerations above suggest that the unconstrained representation have flag vectors of the same bit width as the physical vector width, to support packed SIMD, in a unified (infinite) RF.  But, of course, there will be constrained projections to machine code that have separate mask/flag registers, possibly only a single mask regisyer with a single bit per 32-bit data element.

## Vector Predication

The standard vector predication is 
     Vd[i] := VOP( Va[i] + Vb[i] ) IF Vcond[i] ELSE unchanged
or
     (Vfout,Vd[i]) := VOP( Va[i] + Vb[i] ) IF Vfin[i] ELSE unchanged

Compound conditions are possible
     Vd[i] := VOP( Vs1[i] + Vs2[i] ) IF cond1(Vs1[i]) OR cond2(Vs2[i])

(This last using the "flags associated with each data value approach.)

Conditions associated with inputs convolutions of irregular patches, e.g. 2D (although the general form of such operations involves fractional moves, and hence numeric filtering and inter/extrapolation, not just masking).

SIMT style predication uses a vector mask to indicate control flow where divergent control flow branches in individual SIMT lane threads are mapped to vector masks for the converged execution engine that executes multiple such threads in lockstep.

Standard: SIMT vector ISAs should at the very least have branch if none/any/all mask bit is set (basically, zero/non-zero) (more generally, if none/any/all conditions are met by vector mask/flag element.)

More generally, combined mask computation and none/any/all branches... although this might be done as separate instructions, fused dynamically or if statically projected.

SIMT threading can take advantage of more than a single mask input,
especially if the lane threads are themselves using predicated execution (branchless code):
     Vd[i] := VOP( Vs1[i] + Vs2[i] ) IF intraLaneMask[i] AND interLaneSimtMask[i]
Note, however, that the intraLaneMask[i[ may be packed SIMD in the usual manner (more mask bits for smaller vector element widths),
whereas SIMT lanes probably correspond to a fixed granularity.
I.e. SIMD with a conceptual lane thread, SIMT between.

    Vd.8[i] := VOP( Vs1.8[i] + Vs2.8[i] ) IF cond.intraLaneMask.8[i] AND cond.interLaneSimtMask.32[i]
             where m = SIMT lane width = e.g 32 bits, but n may be 8, 16, or 32... (or even 54 with register pairs)


Although there is value in a SIMT aware compiler adjusting number of threads / lane width per physical vector register as element width changes.















However, the 






