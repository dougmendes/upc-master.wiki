# 4. DirectX 12 Fundamentals

DirectX 12 is a **low-level** graphics API. Older APIs (OpenGL, Direct3D 11) hid a lot: memory
management, synchronisation between CPU and GPU, resource state tracking. Direct3D 12 hands all
of that to the programmer. It is more work, but it gives control and removes driver overhead.

This page goes through every D3D12 object the engine creates, in the order `D3D12Module::init`
creates them (`Source/Render/D3D12Module.cpp`).

---

## 4.1 The CPU and the GPU are two separate computers

The most important idea in D3D12:

- The **CPU** runs your C++ code. It never draws anything itself.
- The **GPU** is a separate processor with its own memory, working **in parallel** with the
  CPU.
- The CPU **records commands** into a list ("set this pipeline, bind this texture, draw 6
  vertices") and **submits** the list to a queue. The GPU executes it **later**, while the CPU
  is already preparing the next frame.

Everything else on this page (command allocators, fences, barriers, frames in flight) exists to
manage this asynchronous relationship.

```mermaid
sequenceDiagram
    participant CPU
    participant Q as Command queue
    participant GPU
    CPU->>CPU: record frame N
    CPU->>Q: ExecuteCommandLists(frame N)
    CPU->>CPU: record frame N+1
    Q->>GPU: run frame N
    CPU->>Q: ExecuteCommandLists(frame N+1)
    GPU-->>CPU: fence: frame N finished
```

---

## 4.2 DXGI: factory and adapter

**DXGI** (DirectX Graphics Infrastructure) is the layer below Direct3D that knows about
graphics cards and monitors. It is shared by D3D11 and D3D12.

### Factory

```cpp
CreateDXGIFactory2(flags, IID_PPV_ARGS(&factory));
```

The factory enumerates adapters and creates swap chains. In Debug, the flag
`DXGI_CREATE_FACTORY_DEBUG` enables DXGI's own validation.

### Adapter

An **adapter** is a GPU, which can be a dedicated card, an integrated GPU or a software
rasteriser. `selectAdapter` asks for them sorted by performance and takes the first one that:

1. is not a software adapter (`DXGI_ADAPTER_FLAG_SOFTWARE`), and
2. can create a D3D12 device. Passing `nullptr` as the output only **tests** the creation
   without creating anything.

```cpp
factory->EnumAdapterByGpuPreference(i, DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE, IID_PPV_ARGS(&currentAdapter));
```

On a laptop with integrated and dedicated GPUs, this picks the dedicated one.

---

## 4.3 The debug layer

```cpp
ComPtr<ID3D12Debug> debugController;
D3D12GetDebugInterface(IID_PPV_ARGS(&debugController));
debugController->EnableDebugLayer();
```

D3D12 does **almost no error checking** by default, for speed. A wrong call can silently
produce garbage or crash the driver. The **debug layer** validates every call and prints clear
messages in the Visual Studio Output window. It must be enabled **before** the device is
created. The engine enables it only in Debug.

The **info queue** goes further:

```cpp
infoQueue->SetBreakOnSeverity(D3D12_MESSAGE_SEVERITY_ERROR, TRUE);
```

With this, the debugger **stops on the exact line** that caused a D3D12 error. That turns "the
screen is black" into "line 213 passed the wrong resource state".

---

## 4.4 The device

```cpp
D3D12CreateDevice(adapter.Get(), D3D_FEATURE_LEVEL_11_0, IID_PPV_ARGS(&device));
```

The **device** represents the GPU. It **creates** every other object: queues, heaps, resources,
pipeline states. It does not draw; drawing happens through command lists.

The **feature level** (`11_0`) is the minimum hardware capability required. Any D3D12-capable
GPU supports it.

The engine stores an `ID3D12Device4`. Newer interface versions add methods; `Device4`, for
example, has `CreateCommandList1`, used by `ModuleResources`.

---

## 4.5 Commands: queue, allocator, list

Three objects work together:

| Object | Analogy | Role |
|---|---|---|
| `ID3D12CommandQueue` | the GPU's inbox | receives finished lists and runs them in order |
| `ID3D12CommandAllocator` | the paper | the **memory** where commands are stored |
| `ID3D12GraphicsCommandList` | the pen | the **interface** used to write commands into an allocator |

### Command queue

```cpp
desc.Type = D3D12_COMMAND_LIST_TYPE_DIRECT;
device->CreateCommandQueue(&desc, IID_PPV_ARGS(&commandQueue));
```

`DIRECT` queues accept every kind of command: draw, compute and copy. (There are also
`COMPUTE` and `COPY` queues for parallel work; the engine does not need them.)

### Allocators and lists: the life cycle

```
Reset(allocator) → Reset(list, allocator) → record commands → Close() → ExecuteCommandLists()
```

Rules that cause most beginner bugs:

1. A list must be **closed** before it is executed.
2. A list must be **reset** before recording again.
3. **An allocator must not be reset while the GPU is still executing commands stored in it.**
   Resetting it frees that memory.

Rule 3 is why the engine has **one allocator per frame in flight** but **only one command
list**. The list is only a recorder and can be reset immediately after `ExecuteCommandLists`;
the allocator keeps the commands alive until the GPU finishes them.

```cpp
ComPtr<ID3D12CommandAllocator> commandAllocators[FRAMES_IN_FLIGHT];
ComPtr<ID3D12GraphicsCommandList> commandList;
```

`createCommandObjects` creates the list and immediately calls `Close()`, because a new list
starts in the recording state, and `preRender` always begins with `Reset`.

---

## 4.6 The swap chain

The **swap chain** is a set of images (**back buffers**) that are shown in the window in turn.
While the monitor displays one, the GPU draws the next one into another. Then they swap.

```cpp
swapChainDesc.Format = DXGI_FORMAT_R8G8B8A8_UNORM;        // 8 bits per channel, 0..1
swapChainDesc.BufferCount = FRAMES_IN_FLIGHT;             // 3 back buffers
swapChainDesc.BufferUsage = DXGI_USAGE_RENDER_TARGET_OUTPUT;
swapChainDesc.SwapEffect = DXGI_SWAP_EFFECT_FLIP_DISCARD; // modern flip model
swapChainDesc.SampleDesc = {1, 0};                        // no MSAA
factory->CreateSwapChainForHwnd(commandQueue.Get(), hwnd, &swapChainDesc, nullptr, nullptr, &swapChain1);
```

- In D3D12 the swap chain is created on the **command queue**, not on the device, because
  presenting is queued work.
- `FLIP_DISCARD` is the efficient modern presentation model: the image is handed to the window
  compositor without a copy, and its old contents are discarded.
- The swap chain is converted to `IDXGISwapChain3` for `GetCurrentBackBufferIndex()`, which
  says which back buffer to draw into this frame.

### Present and vertical sync

```cpp
swapChain->Present(1, 0);
```

The first argument is the **sync interval**. `1` waits for the monitor's vertical blank
(**V-Sync**), so the frame rate is capped at the refresh rate (60, 144...) and there is no
tearing. `0` presents immediately, with uncapped FPS and possible tearing.

---

## 4.7 Resources and heaps

A **resource** (`ID3D12Resource`) is GPU memory with a description: a **buffer** (a flat array
of bytes, such as vertices or constants) or a **texture** (1D/2D/3D with a pixel format, mips
and array slices). Back buffers, the depth buffer, the vertex buffer and the texture are all
resources.

Where memory lives is chosen with the **heap type**:

| Heap type | Lives in | CPU | GPU | Used for |
|---|---|---|---|---|
| `DEFAULT` | video memory (VRAM) | no access | fast read/write | textures, vertex buffers, depth buffer |
| `UPLOAD` | system memory visible to the GPU | write | slow read over PCIe | staging data on its way to `DEFAULT` |
| `READBACK` | system memory | read | write | GPU → CPU (not used here) |

### Committed resources

```cpp
CD3DX12_HEAP_PROPERTIES heapProperties(D3D12_HEAP_TYPE_DEFAULT);
CD3DX12_RESOURCE_DESC desc = CD3DX12_RESOURCE_DESC::Buffer(size);
device->CreateCommittedResource(&heapProperties, D3D12_HEAP_FLAG_NONE, &desc,
                                initialState, nullptr, IID_PPV_ARGS(&buffer));
```

A **committed** resource creates the resource and its own heap in one call. It is the simplest
option. Big engines allocate large heaps and place many resources in them (placed resources),
but that is an optimisation for later.

### The `CD3DX12_...` helpers

`d3dx12.h` is a header-only helper library from Microsoft. Every `CD3DX12_X` class derives from
the plain `D3D12_X` structure and adds constructors with sensible defaults, so instead of
filling 10 fields you write `CD3DX12_RESOURCE_DESC::Buffer(size)`. They produce exactly the
same structures.

### Uploading data: the staging pattern

The CPU cannot write into a `DEFAULT` heap. To put vertices in fast GPU memory,
`ModuleResources::createDefaultBuffer` does:

```mermaid
flowchart LR
    CPU[CPU array] -->|Map + memcpy + Unmap| Up[UPLOAD buffer<br/>staging]
    Up -->|CopyResource on the GPU| Def[DEFAULT buffer]
```

1. Create the destination in `DEFAULT`, in state `COPY_DEST`.
2. Create a staging buffer in `UPLOAD`, `Map` it (get a CPU pointer), `memcpy` the data,
   `Unmap`.
3. Record `CopyResource(destination, staging)` on a command list and execute it.
4. **Wait** for the GPU (`flush()`), because the staging buffer is a local `ComPtr` and is
   released when the function returns.

`ModuleResources` has its **own** allocator and command list for this, separate from the
per-frame ones, because uploads happen during `init`, outside any frame. Waiting for the GPU
after each upload is slow, but it happens only at load time, never per frame.

---

## 4.8 Resource states and barriers

A GPU may store a resource differently depending on how it is used: compressed for rendering,
laid out for sampling, and so on. D3D12 makes you declare every change of use with a
**resource barrier**:

```cpp
CD3DX12_RESOURCE_BARRIER toRenderTarget = CD3DX12_RESOURCE_BARRIER::Transition(
    backBuffers[frameIndex].Get(), D3D12_RESOURCE_STATE_PRESENT, D3D12_RESOURCE_STATE_RENDER_TARGET);
commandList->ResourceBarrier(1, &toRenderTarget);
```

A transition barrier also **synchronises**: the GPU finishes all previous work using the
resource in the old state before starting work in the new state.

States used by the engine:

| Resource | Transitions |
|---|---|
| Back buffer | `PRESENT → RENDER_TARGET` in `preRender`, `RENDER_TARGET → PRESENT` in `postRender` |
| Texture | created in `COPY_DEST`, then `COPY_DEST → PIXEL_SHADER_RESOURCE` after the upload |
| Vertex buffer | created in `COPY_DEST` and copied into (buffers are promoted and decay to common state automatically, so no explicit barrier is needed) |
| Depth buffer | always `DEPTH_WRITE` |
| Upload buffers | always `GENERIC_READ` (required for `UPLOAD` heaps) |

A wrong state is one of the most common D3D12 errors, and the debug layer reports it precisely.

---

## 4.9 Descriptors and descriptor heaps

The GPU does not take a resource pointer directly. It needs a **descriptor** (also called a
**view**): a small block of data that says *what* the resource is and *how* to interpret it
(format, mip range, dimension). One texture can have several views.

| View | Short name | Used for |
|---|---|---|
| Render target view | RTV | drawing into a texture (the back buffers) |
| Depth stencil view | DSV | depth testing (the depth buffer) |
| Shader resource view | SRV | reading a texture in a shader |
| Constant buffer view | CBV | reading constants in a shader |
| Unordered access view | UAV | random read/write from shaders |
| Sampler | | how a texture is filtered and addressed |

Descriptors live in **descriptor heaps**, arrays of descriptors of one category:

| Heap type | Holds | Shader visible? | In the engine |
|---|---|---|---|
| `RTV` | RTVs | no | `D3D12Module::rtvHeap`, 3 descriptors, one per back buffer |
| `DSV` | DSVs | no | `D3D12Module::dsvHeap`, 1 descriptor |
| `CBV_SRV_UAV` | CBVs, SRVs, UAVs | can be | `ModuleShaderDescriptors::heap`, 256 descriptors |
| `SAMPLER` | samplers | can be | `ModuleSampler::heap`, 4 descriptors |

### CPU and GPU handles

A descriptor is addressed with a **handle**:

- a **CPU handle** (`D3D12_CPU_DESCRIPTOR_HANDLE`) to **write** the descriptor (`CreateRenderTargetView`, `CreateShaderResourceView`, `CreateSampler`);
- a **GPU handle** (`D3D12_GPU_DESCRIPTOR_HANDLE`) to tell a **shader** where to read it (`SetGraphicsRootDescriptorTable`). Only shader-visible heaps have GPU handles.

The size of one descriptor **depends on the GPU vendor**, so you must ask for it:

```cpp
descriptorSize = device->GetDescriptorHandleIncrementSize(D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV);
CD3DX12_GPU_DESCRIPTOR_HANDLE(heap->GetGPUDescriptorHandleForHeapStart(), index, descriptorSize);
```

The second line computes `start + index * descriptorSize`: the handle of slot `index`.

### Only one shader-visible heap of each kind

At any moment the command list can have **one** `CBV_SRV_UAV` heap and **one** `SAMPLER` heap
bound with `SetDescriptorHeaps`. Changing heaps in the middle of a frame can be expensive. That
is why:

- `ModuleShaderDescriptors` is a **single, shared** heap, and ImGui's font texture gets a slot
  in it (`ModuleEditor::init` calls `allocateDescriptor()`), instead of ImGui creating its own.
- `ModuleScene::render` binds both heaps together:
  `SetDescriptorHeaps(2, {shaderDescriptors->getHeap(), sampler->getHeap()})`.

### Slot allocation

`ModuleShaderDescriptors::allocateDescriptor()` is a **linear allocator**: it returns
`nextFreeSlot++` and fails with `INVALID_INDEX` when the 256 slots are used up. It is the
simplest possible allocator. It cannot free single slots, which is fine for resources that live
for the whole program.

---

## 4.10 The depth buffer

Without depth testing, whatever is drawn last ends up on top, even if it is behind. The **depth
buffer** stores, per pixel, the depth of the nearest surface drawn so far. A new pixel is kept
only if it is nearer.

```cpp
CD3DX12_RESOURCE_DESC::Tex2D(DXGI_FORMAT_D32_FLOAT, windowWidth, windowHeight, 1, 1, 1, 0,
                             D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL);
```

- `D32_FLOAT`: one 32-bit float per pixel, no stencil.
- It must be the **same size** as the back buffer, so it is recreated on resize.
- `D3D12_CLEAR_VALUE` with depth `1.0` is an **optimised clear value**: clearing to exactly that
  value is faster.
- Each frame, `preRender` clears it to `1.0`, the far plane, so anything drawn is nearer.

---

## 4.11 Fences and frames in flight

The CPU needs to know when the GPU has finished something, to reuse an allocator, to resize, or
to shut down. A **fence** is a 64-bit counter living on the GPU timeline:

- `commandQueue->Signal(fence, value)` queues an instruction: "when you get here, set the
  fence to `value`".
- `fence->GetCompletedValue()` reads the value the GPU has reached.
- `fence->SetEventOnCompletion(value, event)` plus `WaitForSingleObject(event)` makes the CPU
  **sleep** until the GPU reaches `value`.

### `flush()`: wait for everything

```cpp
const UINT64 value = ++fenceValue;
commandQueue->Signal(fence.Get(), value);
waitForFence(value);
```

Signal a new value at the end of everything already queued and wait for it. Afterwards the GPU
is idle. Used at the end of `init`, after each upload, before a resize and at shutdown.

### Frames in flight

Flushing every frame would make the CPU and GPU take turns, each idle half the time. Instead,
the CPU is allowed to run **ahead** by up to `FRAMES_IN_FLIGHT` (3) frames:

```cpp
// preRender
frameIndex = swapChain->GetCurrentBackBufferIndex();
waitForFence(fenceValues[frameIndex]);       // wait only until THIS slot's last frame finished
commandAllocators[frameIndex]->Reset();      // now safe

// postRender
fenceValues[frameIndex] = ++fenceValue;
commandQueue->Signal(fence.Get(), fenceValues[frameIndex]);
```

Each slot (back buffer + allocator) remembers the fence value of the last frame that used it.
Before reusing the slot, the CPU waits for that value only. Usually it has already been
reached, and the wait returns immediately.

| Frame | Slot | CPU waits for |
|---|---|---|
| 0 | 0 | nothing (value 0) |
| 1 | 1 | nothing |
| 2 | 2 | nothing |
| 3 | 0 | frame 0 finished |
| 4 | 1 | frame 1 finished |

---

## 4.12 Resizing the window

When `WM_SIZE` arrives, `D3D12Module::resize`:

1. Reads the new client size, and returns if it is zero or unchanged.
2. `flush()`es: the back buffers cannot be resized while the GPU uses them.
3. Releases its references to the back buffers (`backBuffers[i].Reset()`). `ResizeBuffers`
   fails if anyone still holds one.
4. Calls `swapChain->ResizeBuffers(0, width, height, DXGI_FORMAT_UNKNOWN, 0)`. Zero and
   `UNKNOWN` mean "keep the count and the format".
5. Recreates the RTVs and the depth buffer at the new size.

The camera reads `getWindowWidth()` and `getWindowHeight()` every frame to build the projection,
so the aspect ratio follows the window and the image never stretches (see [Math for 3D](Math-for-3D)).

---

## 4.13 The per-frame command recording

Putting it all together, these are the commands recorded in one frame:

```
preRender (D3D12Module)
  ResourceBarrier            back buffer: PRESENT → RENDER_TARGET
  OMSetRenderTargets         this back buffer's RTV + the DSV
  ClearRenderTargetView      dark blue
  ClearDepthStencilView      1.0
  RSSetViewports / RSSetScissorRects   whole window

render (ModuleScene)
  SetPipelineState, SetGraphicsRootSignature
  SetDescriptorHeaps         CBV/SRV/UAV + sampler
  SetGraphicsRoot32BitConstants   MVP matrix
  SetGraphicsRootDescriptorTable  texture SRV, selected sampler
  IASetPrimitiveTopology, IASetVertexBuffers
  DrawInstanced(6)           the quad
  ... debug draw: grid and axis lines

render (ModuleEditor)
  SetDescriptorHeaps, ImGui draw calls

postRender (D3D12Module)
  ResourceBarrier            back buffer: RENDER_TARGET → PRESENT
  Close, ExecuteCommandLists, Present, Signal
```

The meaning of the `render` commands is the subject of the next page,
[The Graphics Pipeline](The-Graphics-Pipeline).
