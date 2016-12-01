### Why the VM system uses unusual address ranges

In most operating systems, an address range is represented by specifying the pointer to the first byte and the pointer to after the last byte. For example, a possible range would look like this: `begin = 0x114b3000 ,end = 0x114b4000` whereas `0x114b3fff` is the last valid pointer within the range.

But this model has a caveat: If you try to specify "the last 4096 bytes of the 32 bit address space" you end up having a range that looks like this: `begin = 0xfffff000 ,end = 0x100000000`. If you count the zeros in the *end* address, you'll notice, that this integer requires at least 33 bit - a 32 bit integer would have been overflown.

In order to avoid this problem, we specify the first and the last valid address within a range. This model is seldom used in software and - sometimes - bit confusing, but it bears huge benefits.

```c
/* Method to represent a range. */
vaddr_t begin = ...; /* The begin of the address range */
size_t  size  = ...; /* The size of the address range (must be at least 1). */
vaddr_t end   = begin + size - 1; /* Specify the pointer to the last byte. */

/* The range is [begin ... end]. */
```

### First draft

[[[Virtual-Memory.png|alt=First draft]]](Virtual-Memory.png)

### Second draft

[[[Virtual-Memory-2.png|alt=Second draft]]](Virtual-Memory-2.png)

