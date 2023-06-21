* Postscript: https://github.com/AndyGlew/comp-arch.net/blob/master/pfdc-glew.ps

Performance Monitoring Hardware Design Issues for Dynamically Scheduled Processors, Workshop on Profiling Feedback and Dynamic Compilation, PACT 98, Paris, October 1998. Online at http://cseweb.ucsd.edu/~calder/fdo/fdo1/papers/pfdc-glew.ps.Z

 Introduction

Most modern microprocessors have performance monitoring hardware to permitmeasurement of real time andmicroarchitectural events such as cache  misses. Dynamically scheduled processorspose several issues for the design ofperformance monitoring hardware, inparticular imprecision. [ProfileMe97]

This paper makes the following points:

(1) Instrumentation, adding instructions to directly read the performance counters, is imprecise and intrusive, although naïve measures may indicate that otherwise.

(2) In present microprocessors,performance event based interrupt sampling is imprecise, but this imprecision can be managed:

(2a) By aggregating imprecise metrics over long running constructs such as loops.

(2b) By using precise coordinates when available, such as the last branch records in the Intel P6.

(3) Longitudinal sampling eliminates imprecision and is very desirable, but maybe too expensive for some next generation microprocessors.

(4) Other performance monitoring hardware, such as multiple last branch records, or precisely sampling coordinates such as cache miss addresses, is less expensive, and more likely to be seen in next generation microprocessors.

The purpose of this paper is to encourage the use of analytical techniques that can manage imprecision with existing performance monitoring hardware, and with the performance hardware likely to be seen in mass-market microprocessors in the near future.

ISSUE: [[How should reads of the performance counters be ordered with other instructions?]]
*  P6 RDPMC was serialized at the rename pipestage
* ...  Ag comment:  I still think it might be good to provide unsynchronized or on serialized RDPMC and timer,  and require the user to  reform appropriate serialization

ISSUE: imprecision with  and  interrupt-based sampling
*  Ag comment:  Willamette introduced PEBS,  Precise Event-based Sampling, 
**  however in a very expensive way:  sampling to memory, potentially recording the entire register state
**  Ag comment:  I think it would've been better  to spend a much smaller amount of hardware
***  e.g.  tag  uops  in the reorder buffer, so that cache miss loads  can be precisely attributed to a program counter
***  doesn't work so well for stores placed in a store buffer (or for microarchitectures that can [[commit loads data complete]],  e.g. as soon guaranteed precise exception free) -  those would  require program counters in their respective buffers
*  the paper discussed techniques to deal with the imprecision that I had used at Intel, e.g. aggregating over loopsOr by functions

Longitudinal Profiling or Sampling
*  marking instruction/uops/packets as they flow down the pipe
**  recording timestamps and other coordinates as a marked packet flows by
**  deferred sampling, marking packets and sampling retirement, is related, but it is nice to have timestamp information as it flows by pipestages
*   Who else has done longitudinal sampling or profiling?
**   I had 1st encountered this with some IBM performance monitors, which  IIRC   tagged memory operations  across the cache miss TLB miss etc. pipelines. (No,  I don't have references,  probably not an academic paper)
**  at the time DEC ProfileMe (1997)  was the best known example,  although they greatly emphasized pairwise to measure interactions.  Ag comment:  measuring interactions is great, but it also greatly reduces data collection rate.
**  since then AMD introduced Instruction Based Sampling, and most modern ISAs have something similar
*  Ag comment: I missed a big opportunity here
**  P6 did not want to create special registers  for  Longitudinal Profiling
**  but  I also  did the [[P6  Machine Check Architecture]]  which had  a small number of its own sample registers
**   in retrospect I should have considered using the same sample registers for the 2 different purposes, machine check and longitudinal profiling

Last branch records/trace buffers
* P6 N=4-16
* Filtering: Mispredict only, functions, ...
*  the paper says "the last branch record is on the road to becoming architectural". Indeed, at the time of writing in 2023 it has proven to be a very popular feature, and friends of mine have been involved in adding it to RISC-V
*  anecdote:  the last branch records, or rather their near cousin "last branch before interrupt/exception"   was 1 of the very 1st features that I added when I started coding the JE jump execution unit in the original P6 BRTL

Whole machine state sampling
* freezing scan chain  (or at least part of it)
*  reading the scan chain from  a  different core


Conclusion:   evolution of performance monitoring hardware

Pre-1998, pre-P6

1. Simple hardware counters (in P5 generation)

2. Performance interrupt sampling, with imprecise IPs.

3. Last branch records, permitting precise arc profiles.

4. Event filtering logic supporting average queue length and ILP observations

Predicted  next steps -  my short-term performance monitoring agenda as of 1998

5. sample registers, e.g. cache miss addresses

6. trace buffers, e.g. last branch records

 Wish-list -  my longer-term performance monitoring agenda as  of 1998

7.  longitudinal sampling and deferred sampling

8.   pairwise sampling like ProfileMe

 further out:

9. [[stall accounting]]

10. [[whole machine sampling]]


RETROSPECTIVE:

Since 1998, and especially  circa 2020, performance monitoring hardware has become much more accepted.

People constantly complain about the imprecision of performance monitoring,   especially sampling interrupts.
* Although Willamette added PEBS  Precise Event-based Sampling, AFAIK  it's great intrusiveness has limited   its use as a general monitoring system.
*  However, AFAIK there has not been much hardware spent  unless intrusive but more precise event-based sampling.
*  Opportunity:  post-2000  microarchitectures occasionally  attached the program counter PC to memory operations, especially in the load pipe but possibly also in the store pipe, to be used in  prediction and way allocation algorithms.  These PCs could be sampled...
* AFAIK nobody has seriously considered  optimizing  serializations for   RDPMC and RDTSC instructions that read hardware event counters and timestamp counters.  neither  reducing or even eliminating  serialization  or reduced overhead, or  providing increased or fencing instructions, e.g. to guarantee that all  store oriented cache misses have been counted. I think there may still be opportunity here

Interrupt-based profiling, both timer and other event-based, has come into more general use.

Side comment:  some very successful software projects have done "call stack profiling" -  at the profiling interrupt they walk up the stack. Unfortunately, this is not an ubiquitous use. Probably because it takes a bit of care, e.g. to handle the possibility of a page-fault while walking up the user stack. Some folks have suggested providing some of this in hardware, especially since we have return prediction stacks. Ag opinion: I dislike depending on return predictors, since they often do not have complete addresses. But if the hardware is available and sufficient, sure, use it. Nevertheless, this is something that I think software should do more than hardware.

Longitudinal profiling, e.g. AMD Instruction Based Sampling,  has proven quite popular.  
*  AFAIK  sampling mostly time as it flows past,  along with PC and  memory address
*  AFAIK nobody is sampling things like addresses and page table walkers,  although they may be sampling the level of the page table where  a miss has occurred

Pairwise sampling, as in  DEC ProfileMe -  AFAIK not widely used.   

Last Branch Records  have proven very popular.

Stall accounting:  more progress than I expected
*  Itanium provided fairly good stall  or cycle accounting:  tagging "uops" (VLIW syllables) as they   flowed down the pipeline  with stall inducing events like data cache misses.  
**  when there is  a stall at "retirement", or whatever the equivalent is on a VLIW like Itanium,  it is attributed to the most recent  or highest priority stall inducing event
**  Q: what happens when there was more than one stall inducing event on the most recently retired instruction?  I'm sort of prioritization or disintegration is required.
*  I am still not persuaded that this mechanism is accurate for aggressive out of order machines.
**  Nevertheless, IIRC people have won prominent awards  imposing/implementing such cycle/stall accounting
**  perhaps I am wrong, and all of the issues related to out of order dependencies and multiple events have been addressed

Stall accounting: push-out profiling
*   IMHO "push-out profiling" was very important
**  the sort of "doh! I wish I'd thought of it"  thing.
*   P6 team on with its event filtering allowed you to profile cycles that got N=1, 2, 3  uops retired in any cycle
**  i.e. it allowed you to do ILP or IPC profiling when ILP/IPC  was greater than or equal to 1.
*  But it is  even more useful to profile the length of stalls.  "push-outs"
*  when you cannot retire  the full instruction width, start a counter
**  increment the counter for every cycle that you cannot retire anything (or, for every lost retirement opportunity, e.g. uop retirement slots)
**  when you can next retire an instruction/uop,   add the counter value to a histogram,   tagged with the stall attribution of the next instruction.
*  At least that's what you would like to do...  although it has the usual problem that as described above it requires histogram counters.
**  AFAIK histogram counters,  while highly desired by performance analysts,  remain uncommon
*  the usual approximation to HW histogram counters:   interrupt/ event-based sampling of this push-out counter
**  the usual sampling event possibilities: time, number of lost retirement opportunities, ...
**  letting the   sampling interrupt event software handler create the histogram abstraction

Finally,  a mea culpa
*  P6 was my 1st big hardware CPU project
*  prior  to this I had mostly been an operating system performance analysts
*  I defined a whole slew of EMON  performance events
**  mostly by looking for signals that I knew were already present in hardware, and then connecting them to the  him on "mux tree"
*  however, I did not understand the importance of validation.   equivalently, I did not really know that it was my job as a computer architect  to ensure  that the performance events were validated, and that the RTL designers were not with themselves.
*  P6 EMON  was plagued by many  unvalidated  and incorrectly implemented performance events.
**  Notoriously, at one point IIRC  the metric "L1 cache hits"  did not take into account memory requests that were satisfied from the fill buffers.
***  although we learned a lot from this: that a significant fraction of  loads hit the fill buffers and did not need to go to the cache
*  subsequent processors greatly improve the validation of them on performance counters
*   although in retrospect I wish that I had known more about getting performance events validated,   I think that if we had required all performance events to be fully validated we would have lost a lot of useful performance events.   Some of which turned out to be usefully implemented although invalidated;  some of which turned out to be not completely accurate, but nevertheless important. But of course some turned out to be totally useless for people who did not have access to the RTL.
* TBD: [[How to validate hardware performance events and monitors]]

