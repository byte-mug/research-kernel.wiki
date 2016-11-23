# Mistake 1 and Solution.

In *research-kernel* there is a conglomeration of multiple include-directories (for C-headers and so on.) - globally (./include), kernel-wide (./system/include) and architecture-specific (./system/arch/${arch}/include). The architecture-specific includes are also globally accessible/includable from anywhere in the kernel - which is good as long as it doesn't cause conflicts, and the architecture-specific headers offer a standardized interface.

However, there are also headers that define architecture-specific functions for use inside of the HAL, and they have a architecture-specific interface. Those headers are put into a architecture-specific directory (`x86/` for i686).

Currently (for i686) the architecture-name is used for this architecture-specific, HAL-private directory; every architecture has a different name and as such it can *potentially* cause a naming conflict in future releases.

### Solution:

Instead of doing this:
```c
#include <x86/mmu.h>     // i868 only
#include <or1k/mmu.h>    // OpenRISC 1000 only
#include <sparc/mmu.h>   // SPARC only
#include <sparc64/mmu.h> // SPARC64 only
#include <arm/mmu.h>     // ARM-32 only
#include <arm64/mmu.h>   // ARM-64 only
#include <riscv/mmu.h>   // RISC-V only
```

We should (try to) do this:

```c
#include <arch_priv/mmu.h> // all architectures, that have an mmu.h-file
```