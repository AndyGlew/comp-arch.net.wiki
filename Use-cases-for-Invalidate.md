[[Advantages of Invalidate Discard Dirty vs Flushing and Writing Back Dirty Lines]]

I have seen two main use cases for the CMO [[Invalidate Discarding Dirty Data]].

* Embedded systems like network appliances,

* HPC

Both seek the advantage of avoiding unnecessary writebacks. 

The difference between these two cases is mostly in  what mode the software using the invalidate operation is running in.

==  Privileged System SW Invalidate Discarding Dirty ==

Embedded  processor for I/O device/ appliance application,  we are typically working on the standard  non-coherent I/O

     1. P: flush dirty
     2. P: start non-coherent I/O
     3. I/O:  reforms non-coherent DMA write
     4. I/O:  signals processor that I/O is complete
     5. P:  receive signal ( e.g. interrupt handler)
     6. P:  flushes stale data
     7. P:  reads the data that the I/O device wrote

Step #1  might be omitted  if it is known that there  is no dirty data.

However,  #1 cannot be omitted, something must be done to eliminate dirty data that might possibly overwrite the I/O, if there is a possibility of such dirty data.

But: if at step  #1  it is known that the I/O device is going  overwrite any  possible dirty data, it is  unnecessary to write back to dirty data, if the cache protocol permits it,  and if it poses no security problems. This is where the "flush dirty"  operation can be converted into " invalidate discarding dirty".

In an embedded system, frequently this is being done by the most privileged software level. E.g. operating system, or M mode if there is no OS mode.

==  Unprivileged SW Invalidate  Discarding Dirty ==

The example of application software using the "invalidate regarding dirty" or "forget cache line" instruction was based first encounter  with this operation.  in the domain of supercomputers, a.k.a. HPC systems.

The producer/consumer example discussed above applies to  such workloads.

But furthermore:   many HPC systems do large amounts of array processing.   some array processing software produces large temporary arrays. 

E.g. At the time, Fortran 9X was used as the example, with temporaries in array expressions. such as A = B*C + D,  when you do not have a  multiply accumulated instruction => TMP = A*B; A = TMP+D.   at the end of such an array expression  the temporary array TMP is dead.  none of its values need to be written out,  if any remain  dirty in the cache (or even  dirty with regards to a memory checkpoint).

In this example, application software, typically running as an  privileged user, wishes to perform the [[Invalidate Discarding Dirty]],  operation.

Q:  in this be made secure?

A:  Yes:  if the HPC runtime guarantees that the memory allocated to such user mode software  was cleared of any secrets as it was passed from one privileged domain to the other.







