This is a comprehensive Table of Error numbers from Berkeley UNIX. Extracted using a perl program.

errno | val | comment | cat
---|---|---|---
EPERM | 1 | Operation not permitted  |  
ENOENT | 2 | No such file or directory  |  
ESRCH | 3 | No such process  |  
EINTR | 4 | Interrupted system call  |  
EIO | 5 | Input/output error  |  
ENXIO | 6 | Device not configured  |  
E2BIG | 7 | Argument list too long  |  
ENOEXEC | 8 | Exec format error  |  
EBADF | 9 | Bad file descriptor  |  
ECHILD | 10 | No child processes  |  
EDEADLK | 11 | Resource deadlock avoided  |  
ENOMEM | 12 | Cannot allocate memory  |  
EACCES | 13 | Permission denied  |  
EFAULT | 14 | Bad address  |  
ENOTBLK | 15 | Block device required  |  
EBUSY | 16 | Device busy  |  
EEXIST | 17 | File exists  |  
EXDEV | 18 | Cross-device link  |  
ENODEV | 19 | Operation not supported by device  |  
ENOTDIR | 20 | Not a directory  |  
EISDIR | 21 | Is a directory  |  
EINVAL | 22 | Invalid argument  |  
ENFILE | 23 | Too many open files in system  |  
EMFILE | 24 | Too many open files  |  
ENOTTY | 25 | Inappropriate ioctl for device  |  
ETXTBSY | 26 | Text file busy  |  
EFBIG | 27 | File too large  |  
ENOSPC | 28 | No space left on device  |  
ESPIPE | 29 | Illegal seek  |  
EROFS | 30 | Read-only file system  |  
EMLINK | 31 | Too many links  |  
EPIPE | 32 | Broken pipe  |  
EDOM | 33 | Numerical argument out of domain  | math software  
ERANGE | 34 | Result too large  | math software  
EAGAIN | 35 | Resource temporarily unavailable  | non-blocking and interrupt i/o  
EWOULDBLOCK | EAGAIN | Operation would block  | non-blocking and interrupt i/o  
EINPROGRESS | 36 | Operation now in progress  | non-blocking and interrupt i/o  
EALREADY | 37 | Operation already in progress  | non-blocking and interrupt i/o  
ENOTSOCK | 38 | Socket operation on non-socket  | ipc/network software -- argument errors  
EDESTADDRREQ | 39 | Destination address required  | ipc/network software -- argument errors  
EMSGSIZE | 40 | Message too long  | ipc/network software -- argument errors  
EPROTOTYPE | 41 | Protocol wrong type for socket  | ipc/network software -- argument errors  
ENOPROTOOPT | 42 | Protocol not available  | ipc/network software -- argument errors  
EPROTONOSUPPORT | 43 | Protocol not supported  | ipc/network software -- argument errors  
ESOCKTNOSUPPORT | 44 | Socket type not supported  | ipc/network software -- argument errors  
EOPNOTSUPP | 45 | Operation not supported  | ipc/network software -- argument errors  
EPFNOSUPPORT | 46 | Protocol family not supported  | ipc/network software -- argument errors  
EAFNOSUPPORT | 47 | Address family not supported by protocol family  | ipc/network software -- argument errors  
EADDRINUSE | 48 | Address already in use  | ipc/network software -- argument errors  
EADDRNOTAVAIL | 49 | Can't assign requested address  | ipc/network software -- argument errors  
ENETDOWN | 50 | Network is down  | ipc/network software -- operational errors  
ENETUNREACH | 51 | Network is unreachable  | ipc/network software -- operational errors  
ENETRESET | 52 | Network dropped connection on reset  | ipc/network software -- operational errors  
ECONNABORTED | 53 | Software caused connection abort  | ipc/network software -- operational errors  
ECONNRESET | 54 | Connection reset by peer  | ipc/network software -- operational errors  
ENOBUFS | 55 | No buffer space available  | ipc/network software -- operational errors  
EISCONN | 56 | Socket is already connected  | ipc/network software -- operational errors  
ENOTCONN | 57 | Socket is not connected  | ipc/network software -- operational errors  
ESHUTDOWN | 58 | Can't send after socket shutdown  | ipc/network software -- operational errors  
ETOOMANYREFS | 59 | Too many references: can't splice  | ipc/network software -- operational errors  
ETIMEDOUT | 60 | Operation timed out  | ipc/network software -- operational errors  
ECONNREFUSED | 61 | Connection refused  | ipc/network software -- operational errors  
ELOOP | 62 | Too many levels of symbolic links  | ipc/network software -- operational errors  
ENAMETOOLONG | 63 | File name too long  | ipc/network software -- operational errors  
EHOSTDOWN | 64 | Host is down  | should be rearranged  
EHOSTUNREACH | 65 | No route to host  | should be rearranged  
ENOTEMPTY | 66 | Directory not empty  | should be rearranged  
EPROCLIM | 67 | Too many processes  | quotas & mush  
EUSERS | 68 | Too many users  | quotas & mush  
EDQUOT | 69 | Disc quota exceeded  | quotas & mush  
ESTALE | 70 | Stale NFS file handle  | Network File System  
EREMOTE | 71 | Too many levels of remote in path  | Network File System  
EBADRPC | 72 | RPC struct is bad  | Network File System  
ERPCMISMATCH | 73 | RPC version wrong  | Network File System  
EPROGUNAVAIL | 74 | RPC prog. not avail  | Network File System  
EPROGMISMATCH | 75 | Program version wrong  | Network File System  
EPROCUNAVAIL | 76 | Bad procedure for program  | Network File System  
ENOLCK | 77 | No locks available  | Network File System  
ENOSYS | 78 | Function not implemented  | Network File System  
EFTYPE | 79 | Inappropriate file type or format  | Network File System  
EAUTH | 80 | Authentication error  | Network File System  
ENEEDAUTH | 81 | Need authenticator  | Network File System  
ELAST | 81 | Must be equal largest errno  | Network File System  
