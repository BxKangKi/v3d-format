# v3d-format (v1.0.0 / Spec Revision 1)

Portable, zero-dependency C11 (with optional C++17 inline facade) implementation of the Virtual3D container, asset, AI model, and Lua 5.5 scripting specifications.

## Architecture

| Header / Source | Extension | Magic (Version-Free) | Purpose |
|---|---|---|---|
| `include/v3d.h`, `src/v3d.c` | `.v3d` | `Virtual3d` | Pure 3D data container: meshes, primitives, skins, materials, textures (RGBA/BC1/BC3/BC5/ETC2/EAC decode & byte layouts), animations, terrain blend & instance streaming chunks, manifests, metadata (with generic TLV extensions), and ChaCha20-Poly1305 / PBKDF2-HMAC-SHA256 / `.v3k` crypto utilities. |
| `include/v3dx.h`, `src/v3dx.c` | `.v3dx` | `Virtual3dx` | Extended Virtual3D archive layered on `v3d.h`: `V3dType` (`0` = World, `1` = Module), fixed-key skip-by-length custom node streams (`CSTM`/`CNOD`), project JSON configs, model/sound definitions, RIFF WAVE audio, quantized AI model codec & inference (`FP32`/`FP16`/`INT8`/`INT4` tensors and linear/MLP layers), and extended directory records. Reads both `.v3d` and `.v3dx`. |
| `include/v3dlua.h`, `src/v3dlua.c` | `.luac` members in `.v3dx` | `LUAC` | Lua 5.5 compiled script asset codec, metadata TLV script extension (`V3DLUA_EXT_TAG_SCRIPT`), safe sandbox helpers, and standard scripting API contract (Spec 1). |
| `shaders/v3d.hlsl` | `.hlsl` / `.ush` | — | Shared HLSL routines for 4-layer vertex-weighted `Texture2DArray` terrain sampling (`V3D_SampleTerrain`, `V3D_TerrainWeightDebug`) and hemi-octahedral impostor billboards (`V3D_ImpostorWPO_VS`, `V3D_ImpostorBillboardWPO`). |
| `lua/` | `.c` / `.h` | — | Bundled Lua 5.5 C runtime headers (`lua/include/`) and sources (`lua/src/`) for embedding without external system dependencies. |

## Core Specifications (Revision 1)

- **Binary conventions**: Explicit little-endian integers, IEEE-754 binary32/64 floating-point values, length-prefixed UTF-8 strings, and version-free magic identifiers (`Virtual3d`, `Virtual3dx`, `V3DC`, `V3DK`, `LUAC`).
- **Coordinate system**: Centimeters, left-handed Z-up (`+X` forward, `+Y` right, `+Z` up), `XYZW` quaternion order, and Scale → Rotate → Translate transform composition.
- **Schema policy**: Current Spec Revision `1` and library version `1.0.0` across all container headers, member schemas, crypto frames, custom node streams, AI models, and Lua 5.5 script assets.
- **Documentation**: See [`docs/V3D_FORMAT.md`](docs/V3D_FORMAT.md) for the complete 80-byte header layout, member schemas, and binary wire formats.

## Directory Layout

```text
v3d-format/
├── CMakeLists.txt
├── LICENSE
├── README.md
├── docs/
│   └── V3D_FORMAT.md          # Complete Revision 1 binary specification
├── include/
│   ├── v3d.h                  # Pure C11 .v3d core API (+ C++17 facade)
│   ├── v3dx.h                 # Pure C11 .v3dx archive, custom nodes & AI API (+ C++17 facade)
│   └── v3dlua.h               # Pure C11 Lua 5.5 script codec & host API (+ C++17 facade)
├── src/
│   ├── v3d.c
│   ├── v3dx.c
│   └── v3dlua.c
├── shaders/
│   └── v3d.hlsl               # Shared terrain & impostor HLSL functions
└── lua/
    ├── include/               # Bundled Lua 5.5 public headers
    └── src/                   # Bundled Lua 5.5 C runtime sources
```

## Building

Requires a C11 compiler and CMake 3.16+ (or direct compilation of `src/v3d.c`, `src/v3dx.c`, and `src/v3dlua.c` with `-Iinclude`).

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

To build as a shared library (exporting `V3D_API` symbols via `V3D_SHARED=1`):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DV3D_BUILD_SHARED=ON
cmake --build build --config Release
```

If an external `tests/` directory is present in the source tree, `BUILD_TESTING` automatically registers the C11/C++17 test targets and `ctest` suite.

## Data Ownership & Safety

- **Zero-copy views vs. owned buffers**: View APIs (such as `v3dlua_view_script_asset`, `v3dx_custom_node_cursor_next`, and `v3dx_decode_json`) return spans pointing into the caller's input buffer without allocating. Owned decode APIs (`v3dlua_decode_script_asset`, `v3dx_decode_ai_model`, etc.) allocate buffers that must be released with their matching `*_free*` functions.
- **Script packaging (`scripts/<name>.luac`)**: Wrap compiled Lua 5.5 bytecode with `v3dlua_encode_script_asset` before packaging into a `.v3dx` archive. The 2 MiB asset size limit includes the script name and 28-byte header. Header validation checks framing and metadata, not VM instructions; execute bytecode only from trusted builds.
- **Metadata script setters**: Both C and C++ metadata setters reject malformed script frames and treat an empty payload as clearing the script. Check the boolean return value before committing state changes.
- **AI tensor & inference safety**: `v3dx_ai_dequantize_to_f32` and `v3dx_ai_model_infer` validate tensor dimensions, quantization scales/zero-points, and buffer capacities before executing `FP32`, `FP16`, `INT8`, or `INT4` linear/MLP forward passes.
