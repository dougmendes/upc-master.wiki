# 7. Textures, Sampling and Mipmaps

This page follows the texture from a `.jpg` on disk to a filtered colour on the screen:
`ModuleResources::createTextureFromFile`, `ModuleShaderDescriptors`, `ModuleSampler` and the
pixel shader.

---

## 7.1 What a texture is

A **texture** is an image the GPU can read in shaders. Each element is a **texel**. Its
**format** says how a texel is stored. `DXGI_FORMAT_R8G8B8A8_UNORM`, for example, is 4 channels of
8 bits each, read as values from 0 to 1 ("UNORM" means unsigned normalised).

Textures are addressed with **UV coordinates** from 0 to 1, independent of resolution: `(0, 0)` is
the top-left corner and `(1, 1)` the bottom-right.

---

## 7.2 Loading the file with DirectXTex

**DirectXTex** is Microsoft's texture processing library. It loads, converts, resizes, compresses
and generates mipmaps. The engine picks a loader by extension:

```cpp
if (extension == ".dds")      LoadFromDDSFile(filePath, DDS_FLAGS_NONE, nullptr, image);
else if (extension == ".tga") LoadFromTGAFile(filePath, nullptr, image);
else                          LoadFromWICFile(filePath, WIC_FLAGS_NONE, nullptr, image);
```

- **DDS** (DirectDraw Surface) is the GPU-native format: it can hold mipmaps, arrays, cube maps and
  **block-compressed** formats (BC1–BC7) ready to upload as they are.
- **TGA** is a simple uncompressed format common in games.
- **WIC** (Windows Imaging Component) is the Windows codec system for `.png`, `.jpg`, `.bmp` and
  more. It is COM-based, which is why `wWinMain` calls `CoInitialize`.

The result is a `DirectX::ScratchImage`: it owns the pixels of every **subresource** (each mip
level of each array slice) and has a `TexMetadata` with width, height, format, `mipLevels` and
`arraySize`.

---

## 7.3 Mipmaps

### The problem: aliasing

When a texture is far away, one screen pixel covers **many** texels. Sampling one texel per pixel
skips the rest: the image shimmers and shows moiré patterns as the camera moves. This is
**aliasing**.

### The solution: a mip chain

A **mipmap** chain is the texture pre-filtered at successively halved sizes:

```
level 0: 1024 × 1024   (original)
level 1:  512 × 512
level 2:  256 × 256
...
level 10:   1 × 1
```

Number of levels: `floor(log2(max(width, height))) + 1`. The whole chain costs only **about 33%**
more memory (1 + 1/4 + 1/16 + ... = 4/3).

At draw time the GPU estimates how many texels one pixel covers (from how fast UVs change between
neighbouring pixels) and reads from the level where **one texel ≈ one pixel**. Far away surfaces
use small, already averaged levels: no shimmering, and better cache use, so it is also faster.

### Generating them

A `.jpg` has no mips, so the engine generates them:

```cpp
if (image.GetMetadata().mipLevels == 1 && !DirectX::IsCompressed(image.GetMetadata().format))
{
	DirectX::ScratchImage mipChain;
	DirectX::GenerateMipMaps(image.GetImages(), image.GetImageCount(), image.GetMetadata(),
	                         DirectX::TEX_FILTER_DEFAULT, 0, mipChain);
	image = std::move(mipChain);
}
```

- `0` levels means "generate the full chain down to 1×1".
- Block-compressed images cannot be filtered directly (they would have to be decompressed first),
  so they are skipped. Compressed DDS files normally already contain their mips, created offline
  with tools such as `texconv` or NVIDIA Texture Tools.
- `std::move` transfers the new pixel buffer instead of copying it.

---

## 7.4 Creating the GPU texture

```cpp
CD3DX12_RESOURCE_DESC textureDesc = CD3DX12_RESOURCE_DESC::Tex2D(
    metadata.format, metadata.width, metadata.height, metadata.arraySize, metadata.mipLevels);
device->CreateCommittedResource(&defaultHeap, D3D12_HEAP_FLAG_NONE, &textureDesc,
                                D3D12_RESOURCE_STATE_COPY_DEST, nullptr, IID_PPV_ARGS(&texture));
```

The texture lives in the `DEFAULT` heap (fast GPU memory) and starts in `COPY_DEST`, ready to
receive data.

---

## 7.5 Uploading every subresource

Textures cannot be filled with a plain `CopyResource` from a buffer the way the vertex buffer is.
The GPU stores textures in an internal, often **tiled**, layout, and copies from a buffer must
follow strict alignment rules: each row padded to **256 bytes**
(`D3D12_TEXTURE_DATA_PITCH_ALIGNMENT`), and each subresource starting at a **512-byte** boundary.

`d3dx12.h` does the hard part:

1. **Size the staging buffer** with
   `GetRequiredIntermediateSize(texture, 0, subresourceCount)`. It returns the total size of all
   subresources **including** padding. The buffer is created in the `UPLOAD` heap.
2. **Describe each subresource** in a `D3D12_SUBRESOURCE_DATA`: pointer to its pixels, `RowPitch`
   (bytes per row) and `SlicePitch` (bytes per image). The order must be the D3D12 **subresource
   index** order: all mips of slice 0, then all mips of slice 1:

   ```cpp
   for (size_t item = 0; item < metadata.arraySize; ++item)
   	for (size_t level = 0; level < metadata.mipLevels; ++level)
   	{
   		const DirectX::Image* subImage = image.GetImage(level, item, 0);
   		subresources.push_back({subImage->pixels, (LONG_PTR)subImage->rowPitch, (LONG_PTR)subImage->slicePitch});
   	}
   ```

3. **`UpdateSubresources`** copies each subresource into the staging buffer with the correct
   padding (CPU side), then records one `CopyTextureRegion` per subresource on the command list
   (GPU side).
4. **Barrier** `COPY_DEST → PIXEL_SHADER_RESOURCE`, so the pixel shader can read it.
5. **Execute and wait**, because the staging buffer is released when the function returns.

---

## 7.6 The shader resource view (SRV)

A shader cannot use the resource directly; it needs a **descriptor** (see
[DirectX 12 Fundamentals](DirectX12-Fundamentals)):

```cpp
textureSRV = app->getShaderDescriptors()->createSRV(texture.Get());
// inside createSRV:
device->CreateShaderResourceView(resource, nullptr, getCPUHandle(index));
```

Passing `nullptr` as the view description means "a default view of the whole resource": same
format, all mip levels. The returned **index** is stored. At draw time it becomes a GPU handle for
the descriptor table at root parameter 1:

```cpp
commandList->SetGraphicsRootDescriptorTable(1, shaderDescriptors->getGPUHandle(textureSRV));
```

---

## 7.7 Samplers: filtering and addressing

A **sampler** tells `Texture.Sample()` **how** to read the texture: how to filter, and what to do
with UVs outside [0, 1].

### Filtering

| Filter | What it does | Look |
|---|---|---|
| **Point** (nearest) | takes the single nearest texel | sharp, blocky "pixel art" when magnified |
| **Linear** (bilinear) | blends the 4 nearest texels by distance | smooth, slightly blurry when magnified |

A filter is chosen separately for three cases, which is why the enum names are `MIN_MAG_MIP_...`:

- **MAG**nification: the texture is close and one texel covers several pixels.
- **MIN**ification: the texture is far and one pixel covers several texels.
- **MIP**: how to choose between mip levels. `POINT` uses the nearest level; `LINEAR` blends the
  two nearest levels.

The engine uses:

- `D3D12_FILTER_MIN_MAG_MIP_POINT`: nearest texel, nearest mip.
- `D3D12_FILTER_MIN_MAG_MIP_LINEAR`: bilinear inside each level **and** linear between levels.
  Strictly, that is **trilinear** filtering. It is the usual choice to get smooth transitions
  between mip levels, without visible bands where the level changes.

**Anisotropic** filtering (`D3D12_FILTER_ANISOTROPIC`, with `MaxAnisotropy` up to 16) improves
surfaces seen at grazing angles, like a floor stretching away. The engine sets `MaxAnisotropy = 1`
(off).

### Address modes

What happens when a UV is outside [0, 1]? The quad's UVs go from -0.2 to 1.2 to show it:

| Mode | Behaviour | On the quad |
|---|---|---|
| `WRAP` | repeats the texture (uses the fractional part of the UV) | a strip of the opposite side appears at every edge |
| `CLAMP` | clamps the UV to [0, 1] | the edge texels are stretched outwards |
| `MIRROR` | repeats, flipping every other copy | (not used) |
| `BORDER` | outside is a fixed border colour | (not used) |

### Four samplers, one heap

The assignment asks for four combinations. Instead of rebuilding anything when the user changes
the option, `ModuleSampler::init` creates **all four** once, in a shader-visible sampler heap:

```cpp
const D3D12_SAMPLER_DESC samplers[] = {
    makeSamplerDesc(D3D12_FILTER_MIN_MAG_MIP_LINEAR, D3D12_TEXTURE_ADDRESS_MODE_WRAP),   // LinearWrap
    makeSamplerDesc(D3D12_FILTER_MIN_MAG_MIP_LINEAR, D3D12_TEXTURE_ADDRESS_MODE_CLAMP),  // LinearClamp
    makeSamplerDesc(D3D12_FILTER_MIN_MAG_MIP_POINT,  D3D12_TEXTURE_ADDRESS_MODE_WRAP),   // PointWrap
    makeSamplerDesc(D3D12_FILTER_MIN_MAG_MIP_POINT,  D3D12_TEXTURE_ADDRESS_MODE_CLAMP)}; // PointClamp
```

The slot order matches the `ModuleSampler::Type` enum, and a `static_assert` guarantees that the
counts match. Switching sampler at runtime just binds another slot:

```cpp
commandList->SetGraphicsRootDescriptorTable(2, sampler->getGPUHandle(settings.samplerType));
```

The editor combo box writes `settings.samplerType`, and the next frame uses it. Nothing is
recreated.

Other sampler fields:

- `MinLOD = 0`, `MaxLOD = D3D12_FLOAT32_MAX`: all mip levels may be used.
- `MipLODBias = 0`: no bias towards sharper or blurrier levels.
- `ComparisonFunc`: only used by comparison samplers (shadow maps); ignored here.

### Static samplers, the alternative

A root signature can also contain **static samplers**: samplers baked into the root signature,
which need no heap or descriptor table. They are ideal when the sampler never changes. The engine
uses a heap because the user switches between four samplers at runtime.

---

## 7.8 Checking that mipmaps work

1. Choose **Wrap + Point** and move the camera far from the quad, or look at it at a grazing angle.
   Point filtering picks the nearest mip, so the detail drops in visible steps but does not
   shimmer.
2. Choose **Wrap + Bilinear** at the same distance: the levels blend smoothly.
3. Without mipmaps (comment out the generation), the far texture would sparkle as the camera moves.

Graphics debuggers such as **PIX** or **RenderDoc** can show the texture's mip levels directly
(see [Tooling, Build and Debugging](Tooling-Build-and-Debugging)).
