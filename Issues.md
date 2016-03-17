Some potential issues on the original source code:

1. `rsx/core/context.cc`: `DRVI_write32(rsx_ctx->idx, -1, 0x12C0);` is overriden by the next line.
2. `rsx/core/context.cc`: `dma_obj = (void*)rsx_ctx->dma_0A0;` is overriden by the next line.
3. `rsx/object/nv_class.cc`: `arg1` is the type of the NV object (i.e. 4097, 0039, 3089, etc.).
4. `rsx/object/*_class.cc`: `class` is a registered keyword in C++ and quite misleading.
5. `rsx/core/memory.cc`: Shouldn't `if (addr > size)` be `if (addr >= size)`. Otherwise LV1 bug.
6. `rsx/bus/ioif0.cc`: Inconsistent offset type `read/write_bar0*`. Could be LV1 bug.
