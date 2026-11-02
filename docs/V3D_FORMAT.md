# V3D and V3DX file formats, revision 1

The **V3D** specification defines a high-performance, portable binary format for 3D geometric models, scene hierarchies, materials, textures, audio, and archive containers. It is authored specifically for modern simulation and real-time game engines.

---

## 1. Fundamental Conventions

### 1.1 Endianness and Primitive Types
- **Byte Order**: Explicitly **little-endian** across all integer and floating-point types.
- **Floats**: Standard **IEEE-754** single-precision `binary32` (`float`, 4 bytes) and double-precision `binary64` (`double`, 8 bytes).
- **Strings**: Prefixed by an unsigned 32-bit integer length, followed by UTF-8 bytes with **no null terminator**.
- **Memory Limits**: Single members are capped at $2\text{ GiB} - 1$ (`2147483647` bytes). String fields are capped at $64\text{ MiB}$ (and $4096$ bytes for identifier names).

### 1.2 Coordinate Basis and Transforms
- **Coordinate System**: Left-handed Z-up:
  - `+X`: Forward
  - `+Y`: Right
  - `+Z`: Up
- **Unit of Measurement**: Centimeters ($1.0\text{ unit} = 1.0\text{ cm}$).
- **Quaternions**: Component order is $(X, Y, Z, W)$ where $W$ is the scalar real part.
- **Transformation Order**: Scale $\rightarrow$ Rotate $\rightarrow$ Translate:
  $$\mathbf{P}' = \mathbf{T} + \mathbf{R} \cdot (\mathbf{S} \odot \mathbf{P})$$
  Transform components are stored as 10 double-precision IEEE-754 floats ($4 \times \text{quat} + 3 \times \text{trans} + 3 \times \text{scale}$).

---

## 2. Member Payload Formats

Structured members start with a FourCC and an unsigned 32-bit version in little-endian order. Raw media such as RIFF WAVE retains its native layout.

| Family | FourCC | Version | Contents |
|---|---|---|---|
| V3D | `MESH` | 1 | Geometry, vertex streams and morph targets |
| V3D | `SKIN` | 1 | Bone hierarchy and joint mappings |
| V3D | `MATL` | 1 | Material parameters |
| V3D | `TEXR` | 1 | Mip chain, texture format and layers |
| V3D | `ANIM` | 1 | Animation tracks and morph curves |
| V3D | `MANF` | 1 | Member ranges and resource names |
| V3D | `META` | 1 | Scene data and up to 256 extension entries |
| V3DX | `DEFN` | 1 | Model definition |
| V3DX | `JSON` | 1 | UTF-8 JSON payload |
| V3DX | `CSTM` | 1 | Custom nodes, 64-byte padded key fields, up to 16 MiB per node |
| V3DX | `AINN` | 1 | AI model payload inside a custom node |
| Lua | `LUAC` | 1 | Lua 5.5 bytecode, target identifier 505 |

### 2.1 Texture Compression Formats
Texture format codes represent native GPU-friendly layouts:
- `rgba8_unorm` (1), `bgra8_unorm` (2), `r8_unorm` (3), `rg8_unorm` (4)
- `rgba16_float` (5), `r16_float` (6), `r32_float` (7), `rgba32_float` (8), `r16_unorm` (9)
- Block compression (Desktop): `bc1_unorm` (10), `bc2_unorm` (11), `bc3_unorm` (12), `bc4_unorm` (13), `bc5_unorm` (14), `bc6h_ufloat` (15), `bc7_unorm` (16)
- Block compression (Mobile): `astc_4x4_unorm` (20) through `astc_12x12_unorm` (24)
- Block compression (ETC2): `etc2_rgb8_unorm` (30), `etc2_rgba8_unorm` (31)

---

## 3. Archive container layout

The `.v3d` container holds pure 3D data. The `.v3dx` extension supports world and module content, JSON, sound records and compiled scripts. Both use the same 80-byte header. Writers align member offsets to 4,096 bytes.

| Byte offset | Width in bytes | Field |
|---|---|---|
| 0 | 12 | ASCII `Virtual3d` or `Virtual3dx`, padded with zeros |
| 12 | 4 | Header length, 80 |
| 16 | 8 | Archive revision, 1 |
| 24 | 8 | Directory offset |
| 32 | 8 | Directory size |
| 40 | 4 | Directory CRC32 |
| 44 | 4 | Model count |
| 48 | 4 | Sound count |
| 52 | 4 | Flags |
| 56 | 16 | Build GUID |
| 72 | 8 | Crypto block size |

The optional crypto block follows the header. Member ranges must end before or at the directory offset. Codec values are 0 for stored data, 1 for zlib and 2 for encrypted stored data. See `include/v3d.h` and `include/v3dx.h` for the complete field types and limits.

Project archives use `project.json`, `configs/physmats.json`, `configs/sounds.json` and optional `scripts/<name>.luac` records. A script frame contains 28 header bytes followed by the UTF-8 name and the binary chunk. The total size cannot exceed 2 MiB. A borrowed view remains valid only while the original buffer remains alive and unmodified.

## 4. Terrain Shading Contract (`v3d.hlsl` / `v3d.ush`)

The terrain shading pipeline implements an engine-independent HLSL pixel-stage contract (Shader Model 5.0+):
- **Textures**: 4-slice `Texture2DArray` resources representing:
  1. Base Color (`sRGB` view)
  2. Tangent-Space Normals (`Linear` view, RGB UNORM)
  3. ORM (`Linear` view: R = Occlusion, G = Roughness, B = Metallic)
  4. Emissive (`Linear` view)
- **Vertex Attributes**: Vertex RGBA colors represent **layer weights** $[W_0, W_1, W_2, W_3]$. Alpha is layer 3, not opacity.
- **Sampling Strategy**: Derivative-consistent texture sampling using explicit `SampleGrad(Sampler, UVLayer, ddx(UV), ddy(UV))`. This avoids divergent mip calculation artifacts across weight transition boundaries.
- **HLSL Integration**: The HLSL file is directly usable in Custom HLSL shader/material pipelines across engines.
