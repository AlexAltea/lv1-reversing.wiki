Some potential issues:

1. `rsx/core/context.cc`: `DRVI_write32(rsx_ctx->idx, -1, 0x12C0);` will be overriden by the next line.
