The main *advantage* of  such an invalidate operation  is that it can avoid  unnecessary bus traffic due to  writebacks of dirty data that software knows is no longer needed.

A secondary advantage  is that invalidate operations and be inherently faster than FLUSH or CLEAN  operations that might involve dirty cache lines.

If you are doing a whole cache and validation you might be able to flush the entire cache All at once by clearing all validated "instantaneously", 
whereas to flush dirty lines you need to interrogate them one at a time.

But even if you are  flushing or invalidating by cache block address,  it is reasonable to use a larger cache block for invalidate that it is for flush/clean/writeback  of dirty cache lines.

E.g. if you have a single read port on the cache tags, you can only  determine if a cache line is dirty once cycle.  
Whereas, e.g.  for a sectored cache, e.g. with four cache line size sectors or tag,  each separately valid or not, it is quite reasonable
to invalidate all four sectors at the same time, in a single cycle.  

I.e. the natural block size for cache line invalidate operations may be larger than the natural block size for flush/clean/writeback operations.

