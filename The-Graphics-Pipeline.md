# 5. The Graphics Pipeline

The **graphics pipeline** is the sequence of stages the GPU runs to turn vertices into
coloured pixels. Some stages are **programmable** (you write a shader for them); others are
**fixed-function** (you only configure them). This page follows one draw call, the quad, through
every stage, using `Source/Scene/ModuleScene.cpp` and the two shaders in `Source/Shaders/`.

```mermaid
flowchart LR
    IA[Input Assembler<br/>fixed] --> VS[Vertex Shader<br/>programmable]
    VS --> RS[Rasterizer<br/>fixed]
    RS --> PS[Pixel Shader<br/>programmable]
    PS --> OM[Output Merger<br/>fixed: depth test, blend]
    OM --> RT[(Back buffer)]
```

(D3D12 also has hull, domain, geometry, mesh and amplification shader stages. They are optional
and not used here.)

---

## 5.1 The data: vertices

```cpp
struct Vertex
{
	Vector3 position;   // 12 bytes
	Vector2 uv;         // 8 bytes
};
```

The quad is two triangles, six vertices, each with a position in **object space** and a
**texture coordinate** (UV):

```
(-1, 1) ------- (1, 1)
   |  \           |
   |     \        |
   |        \     |
(-1,-1) ------- (1,-1)
```

- Triangle 1: bottom-left, top-left, top-right.
- Triangle 2: bottom-left, top-right, bottom-right.

The UVs go from -0.2 to 1.2 instead of 0 to 1, so the sampler's address mode (wrap or clamp) is
visible at the borders (see [Textures, Sampling and Mipmaps](Textures-Sampling-and-Mipmaps)).
V is flipped (1.2 at the bottom, -0.2 at the top) because images store their first row at the top
and V = 0 is the top of a texture.

The vertices are uploaded once into a `DEFAULT` heap buffer by
`ModuleResources::createDefaultBuffer`. A **vertex buffer view** tells the input assembler where
they are:

```cpp
vertexBufferView.BufferLocation = vertexBuffer->GetGPUVirtualAddress();
vertexBufferView.SizeInBytes = sizeof(vertices);   // 6 * 20 = 120 bytes
vertexBufferView.StrideInBytes = sizeof(Vertex);   // 20 bytes from one vertex to the next
```

A real engine would use 4 vertices plus an **index buffer** (`0,1,2, 0,2,3`) to avoid repeating
shared vertices. With 6 vertices the difference is irrelevant.

---

## 5.2 Input Assembler (IA)

The IA reads vertices from the buffers and groups them into primitives. It needs to know:

**1. The layout of one vertex**, the **input layout**:

```cpp
{"POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, D3D12_APPEND_ALIGNED_ELEMENT, PER_VERTEX_DATA, 0},
{"TEXCOORD", 0, DXGI_FORMAT_R32G32_FLOAT,    0, D3D12_APPEND_ALIGNED_ELEMENT, PER_VERTEX_DATA, 0},
```

| Field | Meaning |
|---|---|
| `"POSITION"`, `0` | **semantic** name and index: the name the vertex shader uses for this input |
| `R32G32B32_FLOAT` | three 32-bit floats (`Vector3`) |
| `0` | input slot (which vertex buffer) |
| `APPEND_ALIGNED_ELEMENT` | byte offset: "right after the previous element" (0, then 12) |
| `PER_VERTEX_DATA` | one value per vertex, as opposed to per instance |

**2. How to group vertices**: `IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST)`
means every 3 vertices form an independent triangle. The debug-draw pass uses `LINELIST` for the
grid.

---

## 5.3 Vertex Shader (VS)

Runs **once per vertex**. Its essential job is to output the vertex position in **clip space**,
the coordinate system the rasterizer expects.

```hlsl
cbuffer Transforms : register(b0)
{
    float4x4 mvp;
};

struct VertexOutput
{
    float2 texCoord : TEXCOORD;
    float4 position : SV_POSITION;
};

VertexOutput main(float3 position : POSITION, float2 texCoord : TEXCOORD)
{
    VertexOutput output;
    output.position = mul(float4(position, 1.0f), mvp);
    output.texCoord = texCoord;
    return output;
}
```

- **HLSL** (High Level Shading Language) is the C-like language of DirectX shaders.
- `cbuffer ... : register(b0)` declares constants that are the same for every vertex. `b0` is
  constant-buffer register 0. The root signature connects it to the data the CPU sends.
- `: POSITION` and `: TEXCOORD` on the inputs are **semantics**: they match the names in the
  input layout. That is how the IA knows which bytes go to which parameter.
- `float4(position, 1.0f)` makes the position **homogeneous**: `w = 1` marks a point, so
  translations apply to it (see [Math for 3D](Math-for-3D)).
- `mul(v, mvp)` transforms the point from object space straight to clip space in one multiply.
- **`SV_POSITION`** is a **system value** semantic: the special output the rasterizer reads.
- `texCoord` is passed through unchanged. The rasterizer will interpolate it for every pixel.

---

## 5.4 Rasterizer (RS)

Fixed-function. For each triangle:

1. **Clipping**: discards parts outside the view volume.
2. **Perspective divide**: divides `x, y, z` by `w`, going from clip space to **normalised device
   coordinates** (NDC): `x, y` in [-1, 1], `z` in [0, 1].
3. **Viewport transform**: maps NDC to pixel coordinates using the viewport set in `preRender`
   (`RSSetViewports`, the whole window).
4. **Culling**: discards triangles facing away from the camera (see below).
5. **Rasterization**: finds every pixel whose centre is inside the triangle, and **interpolates**
   the vertex outputs (the UVs) for each one, with perspective correction.

The **scissor rectangle** (`RSSetScissorRects`) additionally discards pixels outside a rectangle.
The engine sets it to the whole window.

### Back-face culling: why the quad disappears from behind

The PSO uses `CD3DX12_RASTERIZER_DESC(D3D12_DEFAULT)`:

| Field | Default |
|---|---|
| `FillMode` | `SOLID` (`WIREFRAME` would draw only edges) |
| `CullMode` | `BACK` |
| `FrontCounterClockwise` | `FALSE`, so **clockwise** triangles are front faces |
| `DepthClipEnable` | `TRUE` |

Seen from +Z (the starting camera), the quad's vertices are **clockwise**, so it is a front
face. From behind, the same triangles appear counter-clockwise, they are back faces, and they
are culled. For closed meshes, culling halves the work, because back faces are always hidden by
front faces. For a single quad it makes the quad invisible from behind. `CullMode = NONE` would
draw both sides.

---

## 5.5 Pixel Shader (PS)

Runs **once per pixel** covered by the triangle (strictly, once per *fragment*: a candidate
pixel that may still be rejected by the depth test). Its job is to compute the colour.

```hlsl
Texture2D colourTex : register(t0);
SamplerState colourSampler : register(s0);

float4 main(float2 texCoord : TEXCOORD) : SV_TARGET
{
    return colourTex.Sample(colourSampler, texCoord);
}
```

- `t0` is texture register 0 and `s0` sampler register 0, both bound through the root signature.
- `texCoord` is the **interpolated** UV for this pixel.
- `Sample` reads the texture at that UV, filtered and addressed as the sampler says.
- `SV_TARGET` means "write to render target 0", the back buffer.
- The `TEXCOORD` semantic connects the VS output to the PS input.

---

## 5.6 Output Merger (OM)

Fixed-function. For each fragment:

1. **Depth test**: compares the fragment's depth with the depth buffer. With
   `CD3DX12_DEPTH_STENCIL_DESC(D3D12_DEFAULT)`: depth test on, comparison `LESS` (keep the
   fragment if it is nearer), depth write on.
2. **Blending**: combines the new colour with the existing one. `CD3DX12_BLEND_DESC(D3D12_DEFAULT)`
   disables blending, so the new colour replaces the old. ImGui enables alpha blending in its own
   PSO for transparent windows.
3. Writes the result to the render target bound with `OMSetRenderTargets`.

The depth test is what lets the grid and axis be **hidden behind the quad** correctly.

---

## 5.7 Shader compilation

Shaders are compiled **at build time**. Visual Studio's HLSL compiler (`dxc`, **Shader Model
6.0**) turns `SceneVS.hlsl` and `ScenePS.hlsl` into `SceneVS.cso` and `ScenePS.cso` (Compiled
Shader Object) next to the executable. At runtime:

```cpp
const std::vector<uint8_t> vertexShader = DX::ReadData(L"SceneVS.cso");
```

`DX::ReadData` (DirectXTK) just reads the file into bytes. That is why the release folder must
contain the `.cso` files.

Compiling offline catches syntax errors at build time and makes start-up faster. The debug-draw
library is different: it compiles its HLSL **at runtime** from source strings with `D3DCompile`
(that is why `D3DCompiler.lib` is linked).

---

## 5.8 The root signature

Shaders declare registers (`b0`, `t0`, `s0`). The **root signature** describes **what the
application will bind to them and how**. It is the contract between C++ and HLSL.

A root signature is a list of **root parameters**. Each one is one of:

| Kind | Cost in the 64-DWORD budget | What it holds |
|---|---|---|
| Root constants | 1 per 32-bit value | the values themselves, inline |
| Root descriptor | 2 | the GPU address of a buffer |
| Descriptor table | 1 | a pointer into a shader-visible descriptor heap |

The engine's root signature has three parameters:

```cpp
rootParameters[0].InitAsConstants(sizeof(Matrix) / sizeof(UINT32), 0, 0, D3D12_SHADER_VISIBILITY_VERTEX);
rootParameters[1].InitAsDescriptorTable(1, &srvRange, D3D12_SHADER_VISIBILITY_PIXEL);
rootParameters[2].InitAsDescriptorTable(1, &samplerRange, D3D12_SHADER_VISIBILITY_PIXEL);
```

| # | Kind | Register | Visible to | Bound with |
|---|---|---|---|---|
| 0 | 16 root constants (the 4×4 MVP matrix) | `b0` | vertex shader | `SetGraphicsRoot32BitConstants(0, 16, &mvp, 0)` |
| 1 | table with 1 SRV | `t0` | pixel shader | `SetGraphicsRootDescriptorTable(1, textureGpuHandle)` |
| 2 | table with 1 sampler | `s0` | pixel shader | `SetGraphicsRootDescriptorTable(2, samplerGpuHandle)` |

Design choices:

- **Root constants for the MVP**: 16 floats change every frame. Putting them directly in the root
  signature avoids creating and updating a constant buffer. It is the fastest way to send a small
  amount of per-draw data.
- **Descriptor tables for the texture and sampler**: textures and samplers can only be bound
  through descriptors. Switching sampler is just pointing parameter 2 at another slot of the
  sampler heap; nothing is recreated.
- **Shader visibility**: each parameter is visible only to the stage that uses it, which lets the
  driver skip work.
- `ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT` is required because the PSO uses an input layout.

The description is **serialized** to a binary blob (`D3D12SerializeRootSignature`), and the device
creates the root signature from it. If serialization fails, `errorBlob` holds a readable message,
which the engine logs.

---

## 5.9 The Pipeline State Object (PSO)

In older APIs you changed pipeline settings one at a time (blend on, cull off...), and the
driver had to validate and compile combinations at draw time, causing hitches. D3D12 bakes
**everything** into one immutable object, the **PSO**, created once at load time:

```cpp
psoDesc.pRootSignature = rootSignature.Get();
psoDesc.VS = {vertexShader.data(), vertexShader.size()};
psoDesc.PS = {pixelShader.data(), pixelShader.size()};
psoDesc.InputLayout = {inputLayout, _countof(inputLayout)};
psoDesc.PrimitiveTopologyType = D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE;
psoDesc.NumRenderTargets = 1;
psoDesc.RTVFormats[0] = DXGI_FORMAT_R8G8B8A8_UNORM;   // must match the back buffer
psoDesc.DSVFormat = DXGI_FORMAT_D32_FLOAT;            // must match the depth buffer
psoDesc.SampleDesc = {1, 0};                          // no MSAA
psoDesc.SampleMask = UINT_MAX;
psoDesc.RasterizerState = CD3DX12_RASTERIZER_DESC(D3D12_DEFAULT);
psoDesc.BlendState = CD3DX12_BLEND_DESC(D3D12_DEFAULT);
psoDesc.DepthStencilState = CD3DX12_DEPTH_STENCIL_DESC(D3D12_DEFAULT);
device->CreateGraphicsPipelineState(&psoDesc, IID_PPV_ARGS(&pipelineState));
```

The render target and depth formats are part of the PSO, so it must match the buffers it draws
into exactly. A mismatch is a debug layer error.

To draw something with a different state (wireframe, no culling, another shader), you create
**another PSO** and switch with `SetPipelineState`. The debug-draw pass has several PSOs: lines and
points, with and without depth test.

---

## 5.10 The draw call

```cpp
commandList->SetPipelineState(pipelineState.Get());
commandList->SetGraphicsRootSignature(rootSignature.Get());
commandList->SetDescriptorHeaps(_countof(descriptorHeaps), descriptorHeaps);
commandList->SetGraphicsRoot32BitConstants(0, sizeof(Matrix) / sizeof(UINT32), &mvp, 0);
commandList->SetGraphicsRootDescriptorTable(1, shaderDescriptors->getGPUHandle(textureSRV));
commandList->SetGraphicsRootDescriptorTable(2, sampler->getGPUHandle(settings.samplerType));
commandList->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
commandList->IASetVertexBuffers(0, 1, &vertexBufferView);
commandList->DrawInstanced(vertexCount, 1, 0, 0);
```

Order matters in two places: the root signature must be set **before** any root parameter, and
descriptor heaps must be set **before** descriptor tables that point into them.
`DrawInstanced(6, 1, 0, 0)` means 6 vertices, 1 instance, starting at vertex 0 and instance 0.
