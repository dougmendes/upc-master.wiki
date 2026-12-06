# 10. Glossary

| Term | Meaning |
|---|---|
| **Adapter** | A GPU (or software rasterizer) as seen by DXGI |
| **Allocator (command allocator)** | Memory that stores recorded GPU commands; reset only after the GPU finished them |
| **Aliasing** | Shimmering and moiré caused by sampling a texture with fewer samples than texels; fixed by mipmaps |
| **Aspect ratio** | Width / height of the viewport; must match the projection or the image deforms |
| **Back buffer** | A swap chain image the GPU draws into before it is presented |
| **Back-face culling** | Discarding triangles that face away from the camera, decided by vertex winding |
| **Barrier (resource barrier)** | A command that declares a resource changes state (for example render target → present) and synchronises its use |
| **Bilinear filtering** | Blending the 4 nearest texels |
| **Blend state** | How a new pixel colour combines with the existing one |
| **Bounding sphere** | The smallest sphere (centre + radius) enclosing an object; used for focusing and culling |
| **CBV** | Constant Buffer View: a descriptor for a constant buffer |
| **Clip space** | The 4D space the vertex shader outputs to (`SV_POSITION`), before the divide by w |
| **COM** | Component Object Model: Microsoft's binary object standard used by DirectX; reference counted |
| **Command list** | The interface used to record GPU commands |
| **Command queue** | Where closed command lists are submitted for the GPU to execute in order |
| **Committed resource** | A resource created together with its own implicit heap |
| **ComPtr** | Smart pointer that calls `AddRef`/`Release` on COM objects automatically |
| **`.cso`** | Compiled Shader Object: HLSL compiled to bytecode at build time |
| **Delta time** | Time elapsed since the previous frame; used to make movement frame-rate independent |
| **Depth buffer (Z-buffer)** | Per-pixel depth of the nearest surface drawn so far |
| **Descriptor (view)** | Small data block describing a resource and how to interpret it |
| **Descriptor heap** | An array of descriptors of one category (RTV, DSV, CBV/SRV/UAV, sampler) |
| **Descriptor table** | A root parameter pointing to a range of descriptors in a shader-visible heap |
| **Device** | The object representing the GPU that creates every other D3D12 object |
| **DirectXTex** | Microsoft library for loading and processing textures |
| **DirectXTK** | DirectX Tool Kit: input (`Keyboard`, `Mouse`), SimpleMath and helpers |
| **Draw call** | A command that makes the GPU run the pipeline on a set of vertices (`DrawInstanced`) |
| **DSV** | Depth Stencil View: descriptor for a depth buffer |
| **DXGI** | DirectX Graphics Infrastructure: adapters, outputs, swap chains |
| **Euler angles** | Orientation as separate rotations (yaw, pitch, roll) |
| **Feature level** | The minimum set of hardware capabilities requested when creating the device |
| **Fence** | A GPU-side counter used to know when the GPU has reached a point in the queue |
| **Flip model** | Modern presentation (`FLIP_DISCARD`) that hands buffers to the compositor without copying |
| **Flush** | Waiting until the GPU has finished all submitted work |
| **Frame in flight** | A frame submitted to the GPU but not yet finished; the CPU may run ahead by up to `FRAMES_IN_FLIGHT` |
| **Frustum** | The truncated pyramid of space visible to a perspective camera |
| **FOV** | Field of view: the camera's opening angle |
| **Gimbal lock** | Loss of a rotational degree of freedom when two Euler axes align |
| **HLSL** | High Level Shading Language, used to write DirectX shaders |
| **Homogeneous coordinates** | 4D vectors `(x, y, z, w)`; `w = 1` for points, `0` for directions |
| **`HRESULT`** | 32-bit result code returned by COM/DirectX functions; check with `FAILED()` / `SUCCEEDED()` |
| **Immediate mode GUI** | UI described every frame by function calls, with state in the application (Dear ImGui) |
| **Index buffer** | A buffer of vertex indices that lets triangles share vertices |
| **Info queue** | D3D12 debug interface that stores messages and can break into the debugger |
| **Input Assembler (IA)** | Pipeline stage that reads vertices and builds primitives |
| **Input layout** | Description of the fields of one vertex and their semantics |
| **Mipmap** | Chain of pre-filtered, successively halved versions of a texture |
| **Model / View / Projection (MVP)** | The matrices taking a vertex from object space to world, camera and clip space |
| **NDC** | Normalised Device Coordinates: after the divide by w, x and y in [-1, 1], z in [0, 1] |
| **Orbit** | Rotating the camera around a target point at a fixed distance |
| **Output Merger (OM)** | Pipeline stage that runs the depth test and blending and writes to the render target |
| **PCH** | Precompiled header (`Globals.h`) |
| **PIX** | Microsoft's GPU debugger and profiler |
| **Pixel shader (PS)** | Programmable stage that computes the colour of each pixel |
| **Point filtering** | Taking the nearest texel |
| **Present** | Showing the finished back buffer in the window |
| **PSO** | Pipeline State Object: immutable bundle of shaders and fixed-function state |
| **Quaternion** | A 4-component representation of rotation without gimbal lock |
| **RAII** | Resource Acquisition Is Initialization: destructors release resources automatically |
| **Rasterizer (RS)** | Stage that turns triangles into pixels and interpolates vertex outputs |
| **Root constants** | 32-bit values placed directly in the root signature (the MVP matrix here) |
| **Root signature** | Description of what the application binds to the shader registers |
| **RTV** | Render Target View: descriptor for a texture you draw into |
| **Sampler** | Description of how a texture is filtered and addressed |
| **Scissor rectangle** | Rectangle outside which pixels are discarded |
| **Semantic** | Name attached to shader inputs and outputs (`POSITION`, `TEXCOORD`, `SV_POSITION`) |
| **Shader-visible heap** | A descriptor heap the GPU can read during draws (CBV/SRV/UAV or sampler) |
| **SimpleMath** | DirectXTK wrapper over DirectXMath with `Vector3`, `Matrix`... |
| **SRV** | Shader Resource View: descriptor that lets a shader read a texture or buffer |
| **Staging (upload) buffer** | CPU-writable buffer in the `UPLOAD` heap used to copy data into `DEFAULT` resources |
| **Subresource** | One mip level of one array slice of a texture |
| **Swap chain** | The set of back buffers presented to the window in turn |
| **Texel** | One element of a texture |
| **Topology** | How vertices are grouped: triangle list, line list... |
| **Translation unit** | One `.cpp` file plus everything it includes; compiled independently |
| **Trilinear filtering** | Bilinear filtering in two mip levels, blended linearly |
| **UAV** | Unordered Access View: descriptor for random read/write from shaders |
| **UV** | Texture coordinates, from (0, 0) at the top-left to (1, 1) at the bottom-right |
| **Vertex shader (VS)** | Programmable stage run once per vertex; outputs clip-space position |
| **Viewport** | Mapping from NDC to the pixel rectangle of the render target |
| **V-Sync** | Waiting for the monitor's refresh before presenting (`Present(1, 0)`) |
| **WIC** | Windows Imaging Component: OS codecs for PNG, JPG, BMP |
| **Winding order** | Whether a triangle's vertices appear clockwise or counter-clockwise on screen |
| **`WndProc`** | The window procedure that receives Windows messages |
| **Z-fighting** | Flickering between two surfaces at almost the same depth, due to limited depth precision |
