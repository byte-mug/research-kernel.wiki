### First draft

```c
vm_bstore_t ops {
    void bs_destroy (vm_bstore_t bs);
    int  bs_commit  (vm_bstore_t bs, u_intptr_t size,int *isAdv);

    /*
     * Simple Read/Write functions.
     */
    int  bs_read    (vm_bstore_t bs, u_intptr_t offset, vm_mem_t mem);
    int  bs_write   (vm_bstore_t bs, u_intptr_t offset, vm_mem_t mem);

    /*
     * Advanced IO functions:
     *
     * Sometimes it is desireable to obtain a specific piece of memory.
     * This is the case, whereever someone needs shared memory.
     */
    int  bs_obtain  (vm_bstore_t bs, u_intptr_t offset, u_intptr_t size,
                     vm_mem_t *mem);
    int  bs_release (vm_bstore_t bs, u_intptr_t offset, vm_mem_t *mem);
}
```

