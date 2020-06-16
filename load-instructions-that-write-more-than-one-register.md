For  load instructions that write more than one register

E.g. 64-bit loads On a machine with 32-bit registers,  writing to a register pair

if  you want compatibility between 64-bit code  that only needs to write one register and 32-bit code  that needs to write  two registers

and if the 64-bit ISA  define aligned 64-bit loads to be atomic (as  is quite common)

then  the 32-bit code should be treated as a single op that loads a 64-bit value atomically and writes to registers

otherwise you can have incompatibility between the 64-bit code and the 32-bit code in a multiprocessor system. 32-bit code would require locks where the 64-bit code does not

As for not naturally aligned -  most ISAs do not define single access atomicity not naturally aligned. At the most they might say that the lower half and the upper half are individually aligned, but the pair has no ordering. (When I  defined misalignment behavior for MIPSr6  I tried to get away with defining no atomicity when misaligned,  saying that the memory bytes  could be accessed separately, in any order, to simplify trap and emulate code.)

As for page-faults on one of the halves  of a misaligned access,  it is typical to require that both pages be loaded into memory, and the entire instruction restarted so that there is no page-fault the second time around.   Of course this requires the OS do things to guarantee forward progress, but it's pretty standard.  In fact, I think that most OSs are not even aware that this can go wrong.  You'd have to be taking a lot of page-faults  it to go wrong. (I'm just paranoid about things like this:  in my first job on real-time UNIX we always  "what if this code was in a nuclear power plant"?  although in  really hard real-time  systems you probably disallow  misaligned accesses)

Amusing trivia: Intel x86  virtual real mode 80-bit accesses could span 3 pages... 

I think  requiring the entire instruction be restarted is reasonable for small  aligned accesses:  8/16/32/64.  maybe 128 or 256. The latter if you are doing  CHERI style fat pointer capability descriptors.  Many linked data structure algorithms depend on pointer loads and stores being atomic.   For the capability instruction set architectures I tried and failed do at Intel (an emasculated version shipped as Intel MPX),  which had  capability descriptors that were not adjacent to the pointer data,  I was able to use the existing Intel x86 atomicity mechanisms to provide 2-location  atomic load and stores. (It helped that I  was involved in the line for  was involved in the line for 626.)  But we did not have atomic RMWs,  and would not until CAS2  became available instruction set.