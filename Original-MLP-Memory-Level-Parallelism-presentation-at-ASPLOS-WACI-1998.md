PDF: https://github.com/AndyGlew/comp-arch.net/blob/master/MLP%20Presentation%20at%20ASPLOS%2098%20WACI.pdf
MS WORD .docx: https://github.com/AndyGlew/comp-arch.net/blob/master/MLP%20Presentation%20at%20ASPLOS%2098%20WACI.docx

Context: after P6 / Pentium Pro,  Intel Oregon decided to pursue  extremely high clock rate architectures,  e.g. the Willamette/Pentium 4 "fireball".  Supposedly because they believed it was either impossible to achieve higher IPC/ILP, or that it was easier to do so by high clock rates.  

Indeed, one of the first Willamette microarchitecture proposals amounted to a prescheduled in-order machine  with  runahead/restart:  in-order fetch and decode,  probably register renaming, then what I call a "scoreboard" containing expected  ready times for different registers,  with these renamed instructions being inserted into a timing wheel.  instructions executed when the wheel reached their position. If the instruction was not ready, they might be reinserted on the wheel at a  new scheduled time.  very long latency  events like cache misses might either require multiple such reschedulings, or might be  skipped past in a run ahead manner,  with execution state restarted when the long latency event finally completes, either completely afresh or from a structure like the timing wheel.

(Ultimately Willamette ended up with a different microarchitecture: in-order  queues,  feeding a small  out of order micro dataflow scheduler. In-order queues, for high clock rate. Out of order scheduling to permit "slip" and slightly more dynamic behavior than the original timing wheel.  ultimately of course  Willamette ended up having major microarchitecture problems relating to the  replay strategy. Replay tornadoes. The 1st microarchitecture that I encountered that had a "ultimate  live lock detector".    I sometimes wonder if it might've been better for Willamette to have gone with pure original  timing wheel approach.

This emphasis on high clock rate and reduced ILP caused me  to do some soul-searching, since after all I was  a loud advocate of out of order dynamic dataflow microarchitectures.

Out of this arose MLP - Memory Level Parallelism.   

Based on the realization that whether or not  you wanted to build a high-frequency narrow design with a reduced ILP or a lower frequency wide  sign with increased ILP,  there was an orthogonal issue:   how many memory operations, cache misses, TLB misses, etc. could you keep in flight?      Either you need  enough out of  order buffering and  a large enough scheduling window  to  initiate a large number of cache misses, and keep track of their dependent instructions, or you needed the moral equivalent with a run ahead/replace/restart microarchitecture.

Hence this MLP talk which was given at the 1st ASPLOS "The Wild and Crazy Ideas" Session, October 1998

"MLP yes! ILP no?" in Proc. ASPLOS Wild and Crazy Ideas Forum, San Jose, CA, Oct. 1998. 

For many years the slides to my talk were kept  at UC Berkeley at http://www.cs.berkeley.edu/~kubitron/asplos98/slides/andrew_glew.pdf.

Similarly for many years they were kept on my Google drive.

As of 2023-06-20 I am placingg the slides in this GitHub, where I hope to augment the discussion of MLP.


---


Obviously MLP can  be extracted  more easily for multithreaded parallel applications,  at least up to the number of threads (modulo inter-thread dependencies).

This talk emphasized  MLP from the point of view of single threaded applications.

In particular,  at the time I was pursuing hardware optimizations that amounted to converting linearly lists into tree structures or skip lists. I.e. changing the O(n)  traversal time for a linear link list into O(log(N)).   I proposed to do this by [[compressing cache lines in place]]  and storing skip list style pointers in the space freed up in the cache line.

However, although this was 1 of my examples, it is not the only or even the most important aspect of MLP. MLP is a more general concept.


TBD:  Yada yada yada,
