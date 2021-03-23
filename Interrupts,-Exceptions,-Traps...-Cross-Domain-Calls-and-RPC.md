There are really only a few basic techniques in interrupt architecture:
* Interruptee 
  * what state gets saved
  * where does it get saved to
  * who or what does the saving
* Interrupt Handler
  * what state gets loaded
  * where does it come from
  * who or what does the loading
and, ultimately, the reverse process for a return to the interrupted code. In most cases there is no need to save the interrupt handler state before reloading the interruptee state, in some systems the interrupt handler is actually a coroutine.

All non-trivial interrupts and traps and exceptions ultimately have to have state saved to memory.  This is almost by definition, if non-trivial means that interrupts can be nested or reentrant, and if the interrupt handler has a call stack of moderate depth.

This is pretty much the same as with function calls: if a call can be nested, state will ultimately need to be saved to memory. Usually on a classic stack, but not always - stackless Python, continuations, cactus stack.  CISCs have CALL instructions that store the PC directly to a memory stack. RISCs often have branch-and-link instructions, since leaf functions that make no more nested calls can be a useful performance optimization.  The branch-and-link target register may be fixed or hardwired, or it may be any of the general purpose registers. In any case, the link register is caller save - the caller must have saved anything they were keeping in that register before the call. Typically at least one more register, a frame pointer on the stack (or a scratch area, if you remember the early days of FORTRAN before stacks and reentrancy). 

Similarly, for interrupt handlers:

* What state gets saved and reloaded
* At the very least any interruptee state that is going to have been overwritten on entry to the interrupt handler must be saved (or switched).


