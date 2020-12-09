Tiling is a useful technique, that can improve memory system performance wrt TLBs and caches.

Performing tiled address transformations in hardware is possible. This page discussions issues related to doing so.

__TOC__

= Motivation: 2D neighborhoods = 

Consider a large 2D array, allocated in memory in row-major order.  In such an array, consecutive memory addresses correspond to elements of the same row of the array. (Except where one row ends and the next begins. Array dimensions are often padded so that does not occur within the same cache line, and sometimes within the same (small 4K) page of virtual memory.)

However, much software accesses "nearest neighbors".  E.g. a computation on A[i,j] may access A[i-1,j], A[i+1,j], A[i,j-1] and A[i,j+1].  An N by N neighborhood in a standard, untiled, manner will involve accessing at least N different cache lines, and N different pages if the row size in bytes exceeds the page size, multiplied by the number of cache line or page granules per row of the array.

For very large neighborhoods, such as those found in some image processing codes, the untiled neighborhood by itself may be comparable to the size of the cache or TLB. 

In other situations the neighborhoods by themselves may fit, but software that traverse an entire row at a time may thrash the cache. loop traversal may not. Loop optimizations such as cache blocking can improve this situation, but are not always possible.

There have been software libraries that allocate such arrays in a tiled manner - instead of allocating in row-major order, they change the mapping of array elements to memory locations. Thereby minimizing the number of cache lines or TLB entries coveri9ng a given 2D neighborhood. But this incurs software overhead, and AFAIK is not supported by any common programming language standard.

The hardware address transformations described here perform the necessary address transformations that such software systems provide - thereby reducing overhead.

== Generalized to N dimensional data ==

TBD: Obvious.

== Hardware Tiling is Common in Physical Memory, Not So Common in Virtual ==

Tiling is common, e.g. in GPUs, graphics framebuffers.  Usually in the form of special hardware that transforms a pre-tiled physical address to a post-tiled physical address - but only for certain physical address ranges. Therefore, not generally useable.

Tiling can be made more generally useful by performing in on virtual addresses, for ordinary DRAM.  OS support, of course, would be required.

(Or, similarly, by making the OS aware of physical memory ranges that can be tiled, so that the OS can map virtual address pages to it.  But since such physical address ranges are restricted, both in memory size and tiling parameters, this is less than  generally useful.)


== Tiling Address Trabnsformation ==

To tile an address, wherher physical or virtual, one typically swaps two bitfields of the address.

Franklin92 illustrates this as
{| class="wikitable"
|Yaddr
|
| Xaddr
|
|-
|Yupper|Ylower|Xupper|Xlower
|}

 

= References = 

* James Franklin, Kodak: "Tiled Virtual Memory for Linux", Summer '92 USEnix, pp 99-, https://www.usenix.org/legacy/publications/library/proceedings/sa92/franklin.pdf