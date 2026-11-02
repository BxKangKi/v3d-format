# v3d-format (v1.0.0 / Spec Revision 1)

Portable, zero-dependency C11 (with optional C++17 inline facade) implementation of the pure Virtual3D (`.v3d`) 3D container specification.

## Architecture

| Header / Source | Extension | Magic (Version-Free) | Purpose |
|---|---|---|---|
| `include/v3d.h`, `src/v3d.c` | `.v3d` | `Virtual3d` | Pure 3D data container: meshes, primitives, skins, materials, textures (RGBA/BC1/BC3/BC5/ETC2/EAC decode & byte layouts), animations, terrain blend & instance streaming chunks, manifests, metadata (with generic TLV extensions), and ChaCha20-Poly1305 / PBKDF2-HMAC-SHA256 / `.v3k` crypto utilities. |
| `shaders/v3d.hlsl` | `.hlsl` / `.ush` | — | Shared HLSL routines for 4-layer vertex-weighted `Texture2DArray` terrain sampling (`V3D_SampleTerrain`, `V3D_TerrainWeightDebug`) and hemi-octahedral impostor billboards (`V3D_ImpostorWPO_VS`, `V3D_ImpostorBillboardWPO`). |

> Engine-specific archive extensions (`.v3dx`) and Lua scripting contracts (`v3dlua`) live in `V3DRuntime`, layered on top of this pure `.v3d` format.

## Core Specifications (Revision 1)

- **Binary conventions**: Explicit little-endian integers, IEEE-754 binary32/64 floating-point values, length-prefixed UTF-8 strings, and version-free magic identifiers (`Virtual3d`, `V3DC`, `V3DK`).
- **Coordinate system**: Centimeters, left-handed Z-up (`+X` forward, `+Y` right, `+Z` up), `XYZW` quaternion order, and Scale → Rotate → Translate transform composition.
- **Schema policy**: Spec Revision `1` and library version `1.0.0` across all container headers, member schemas, and crypto frames.
- **Documentation**: See [`docs/V3D_FORMAT.md`](docs/V3D_FORMAT.md) for the complete 80-byte header layout, member schemas, and binary wire formats.

## Directory Layout

```text
v3d-format/
├── CMakeLists.txt
├── LICENSE
├── README.md
├── docs/
│   └── V3D_FORMAT.md          # Complete Revision 1 .v3d binary specification
├── include/
│   └── v3d.h                  # Pure C11 .v3d core API (+ C++17 facade)
├── src/
│   └── v3d.c
└── shaders/
    └── v3d.hlsl               # Shared terrain & impostor HLSL functions
```

## Building

Requires a C11 compiler and CMake 3.16+ (or direct compilation of `src/v3d.c` with `-Iinclude`).

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

To build as a shared library (exporting `V3D_API` symbols via `V3D_SHARED=1`):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DV3D_BUILD_SHARED=ON
cmake --build build --config Release
```

## Data Ownership & Safety

- **Explicit memory ownership**: Decoded `.v3d` structs allocate owned buffers that must be released with their matching `v3d_*_free` functions (or managed automatically via the C++17 RAII wrappers in `v3d.h`).
- **Strict bounds & validation**: All readers validate section offsets, element counts, string lengths, and ChaCha20-Poly1305 authentication tags before exposing decoded geometry or texture data.
