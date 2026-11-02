# Bundled Lua 5.5 Runtime

This directory bundles the official **Lua 5.5** C runtime (MIT License, Copyright © 1994–2025 Lua.org, PUC-Rio) so `v3d-format` is self-contained and guaranteed to match the Lua 5.5 bytecode/API contract in `include/v3dlua.h`.

## Directory Layout
- **`lua/include/`**: Public Lua 5.5 API headers (`lua.h`, `luaconf.h`, `lualib.h`, `lauxlib.h`, `lua.hpp`).
- **`lua/src/`**: Core Lua 5.5 C library sources (`*.c`, 32 files) and internal headers (`*.h`, 23 files). Standalone CLI/amalgamation entrypoints (`lua.c`, `luac.c`, `onelua.c`) are excluded so the runtime can be embedded directly into any application or engine without `main()` or duplicate-symbol conflicts.

## Building as a Static Library (C11)
```bash
cc -std=c11 -O2 -Ilua/include -Ilua/src -c lua/src/*.c
ar rcs liblua55.a l*.o
```
