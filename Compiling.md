# Cross compilation for windows from an ubuntu host

## Current workarounds/issues

### Windows.h
`scnlib` expects `<Windows.h>` but only `<windows.h>` exists, just need to copy/link it so it can locate it.

### Threads
The posix thread model is required - probably due to library expectations. This can be achieved by updating alternatives
and selecting the posix thread model, or modifying the toolchain file.

```
sudo update-alternatives --config x86_64-w64-mingw32-g++
sudo update-alternatives --config x86_64-w64-mingw32-gcc
```

### Aligned allocation

`gau2grid` uses `aligned_alloc` as it detects `GNUC`. Need to set `CMAKE_C_FLAGS` (and maybe `CMAKE_CXX_FLAGS`) to include
`-D__GG_NO_PRAGMA`.

