# V3D - Portable 3D Asset Format, Lua 5.5 Bytecode Scripting & Terrain Shading

- **Core Implementation**: Pure C11 (`-std=c11`, zero external dependencies) with an optional C++17 inline facade (`#ifdef __cplusplus`)
- **Format Specification**: `1.0.0` (Archive Revision `1`, 80-byte fixed header, 4096-byte alignment)
- **Scripting Runtime**: Bundled Lua `5.5` (compiled bytecode `'LUAC'` only)
- **Shader Contract**: HLSL SM 5.0+ ([shaders/v3d.hlsl](shaders/v3d.hlsl))
- **License**: [MIT License](LICENSE)

**V3D** is an engine-agnostic, high-performance 3D asset serialization format, 4KB-aligned streaming archive container, and portable Lua 5.5 scripting contract designed for simulators, game engines, and custom graphics pipelines.

The repository contains four self-contained components:

1. **`include/v3d.h` & `src/v3d.c`**: Pure C11 binary file format library for encoding, decoding, validating, and streaming 3D meshes, skeletons, animations, materials, layered/mipped textures (with software BC1/BC3/BC5/ETC2/EAC decoders), scene metadata, compiled Lua 5.5 bytecode payloads (`'LUAC'`), and multi-asset `.v3d` archives.
2. **`include/v3dlua.h` & `src/v3dlua.c`**: Pure C11 portable Lua 5.5 sandbox helpers and engine-agnostic standard scripting API contract (`v3dlua_*` C11 ABI + `v3d::lua_api` / `v3d::lua_compat` C++17 facade).
3. **`lua/include/` & `lua/src/`**: Bundled official **Lua 5.5** C runtime (MIT License) with standalone CLI entrypoints (`lua.c`, `luac.c`, `onelua.c`) excluded for clean embedding.
4. **`shaders/v3d.hlsl`**: Engine-independent HLSL shader library providing derivative-consistent 4-layer terrain shading.

## Key Highlights

- **100% Engine-Agnostic Pure C11 Core**: Zero engine-specific macros or third-party dependencies. Export symbols for shared libraries (`.dll` / `.so` / `.dylib`) by defining `-DV3D_SHARED=1`.
- **Bytecode-Only Lua 5.5 (`'LUAC'`)**: Scripts embedded in `.v3d` archives store verified Lua 5.5 compiled bytecode (`'LUAC'`) with CRC32 integrity checks, avoiding runtime source compilation overhead and preventing text injection.
- **High-Throughput Streaming & Integrity**:
  - Slicing-by-4 static CRC32 table (zero runtime initialization, thread-safe).
  - Lock-free POSIX `pread`/`fstat` streaming on macOS/Linux (zero per-read `fopen`/`fclose` overhead).
  - O(N log N) duplicate GUID directory validation and overflow-checked array allocations.
- **Authored Simulation Coordinates**: Left-handed Z-up (`+X` forward, `+Y` right, `+Z` up) in centimeters, `XYZW` quaternions, and Scale → Rotate → Translate (TRS) transforms.

## Repository Structure

```text
.
├── LICENSE                     # MIT License
├── README.md                   # Documentation and quick start
├── docs/
│   └── V3D_FORMAT.md           # Complete binary format and archive specification
├── include/
│   ├── v3d.h                   # Pure C11 binary format & archive API (+ optional C++17 facade)
│   └── v3dlua.h                # Pure C11 Lua 5.5 compatibility & standard API (+ C++17 facade)
├── src/
│   ├── v3d.c                   # Pure C11 binary codecs, archive I/O & texture block decoders
│   └── v3dlua.c                # Pure C11 vector math & standard Lua 5.5 API catalog
├── lua/
│   ├── README.md               # Bundled Lua 5.5 license & build notes
│   ├── include/                # Public Lua 5.5 API headers (lua.h, luaconf.h, lualib.h, lauxlib.h, lua.hpp)
│   └── src/                    # Lua 5.5 C runtime sources (32 .c files) & internal headers
└── shaders/
    └── v3d.hlsl                # HLSL terrain shading contract (SM 5.0+)
```

## Quick Start: Pure C11

```bash
# Static / embedded build (default)
cc -std=c11 -O2 -Iinclude -c src/v3d.c src/v3dlua.c
cc -std=c11 -O2 -Iinclude your_app.c v3d.o v3dlua.o -lm -o your_app

# Optional: compile bundled Lua 5.5 runtime
cc -std=c11 -O2 -Ilua/include -Ilua/src -c lua/src/*.c
ar rcs liblua55.a l*.o

# Optional: shared library (.dll / .so / .dylib) export
# Define -DV3D_SHARED=1 when building and consuming a shared library
# (src/v3d.c and src/v3dlua.c define V3D_BUILDING_CORE automatically).
```

## Specification Reference

For member FourCC signatures, chunking layouts, LOD arrays, and streaming semantics, see [docs/V3D_FORMAT.md](docs/V3D_FORMAT.md).

## License

MIT License. Copyright (c) 2026 BxKangKi.
