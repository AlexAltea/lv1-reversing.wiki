Some potential issues on the original source code:

1. `rsx/core/context.cc`: `DRVI_write32(rsx_ctx->idx, -1, 0x12C0);` is overriden by the next line.
