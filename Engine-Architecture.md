# 3. Engine Architecture

This page explains how the engine is organised: which systems exist, how they talk to each
other, in which order they run, and who owns what.

---

## 3.1 Why an architecture at all?

A first DirectX program usually puts everything in one file: create the device, load a texture,
draw, all in `main`. It works for a triangle, and becomes unmanageable after that. An engine
splits the work into **systems with one responsibility each**, and gives them a common shape so
that the core can drive them without knowing what they do.

This engine uses the **module** pattern: every system is a `Module`, and an `Application`
owns the list of modules and calls them in a fixed order.

---

## 3.2 The modules

| Module | File | Responsibility |
|---|---|---|
| `ModuleInput` | `Platform/ModuleInput` | Creates the DirectXTK keyboard, mouse and gamepad singletons |
| `D3D12Module` | `Render/D3D12Module` | Device, command queue, swap chain, depth buffer, fences. **Owns the frame.** |
| `ModuleResources` | `Render/ModuleResources` | Creates GPU buffers and textures and uploads data to them |
| `ModuleShaderDescriptors` | `Render/ModuleShaderDescriptors` | The shader-visible CBV/SRV/UAV descriptor heap; hands out slots |
| `ModuleSampler` | `Render/ModuleSampler` | The shader-visible sampler heap with the four sampler combinations |
| `ModuleCamera` | `Scene/ModuleCamera` | Reads input, moves the camera, builds the view and projection matrices |
| `ModuleScene` | `Scene/ModuleScene` | The quad: vertex buffer, texture, root signature, pipeline state; draws it plus the grid and axis |
| `ModuleEditor` | `Editor/ModuleEditor` | The ImGui "Scene" window: FPS, toggles, sampler selection |

Two helper classes are **not** modules, because they have no life cycle of their own. They are
owned by a module:

- `DebugDrawPass` (owned by `ModuleScene`) draws lines for the grid and the axis.
- `ImGuiPass` (owned by `ModuleEditor`) wraps the ImGui Win32 and DX12 back ends.

---

## 3.3 Creation order is dependency order

`Application::Application` creates the modules in this order:

```
Input → D3D12 → Resources → ShaderDescriptors → Sampler → Camera → Scene → Editor
```

The order is not arbitrary. Each module may only use modules **created before it**:

- `D3D12` must exist before anything that creates GPU objects, because they all need the device.
- `Resources`, `ShaderDescriptors` and `Sampler` must exist before `Scene`, which loads a
  texture, creates an SRV and binds a sampler.
- `Camera` runs its `update` before `Scene` renders, so the scene always uses this frame's
  matrices.
- `Editor` is last, so ImGui is drawn **on top** of everything else.

Shutdown runs in **reverse** order: the last module created is the first destroyed. Nobody is
destroyed while a module that depends on it still exists.

```mermaid
flowchart TB
    App[Application] --> Input[ModuleInput]
    App --> D3D[D3D12Module]
    App --> Res[ModuleResources]
    App --> Desc[ModuleShaderDescriptors]
    App --> Samp[ModuleSampler]
    App --> Cam[ModuleCamera]
    App --> Scene[ModuleScene]
    App --> Ed[ModuleEditor]

    Res --> D3D
    Desc --> D3D
    Samp --> D3D
    Cam --> D3D
    Cam -.->|Keyboard::Get / Mouse::Get| Input
    Scene --> Res
    Scene --> Desc
    Scene --> Samp
    Scene --> Cam
    Ed --> Scene
    Ed --> Desc
```

Solid arrows are calls through `app->getX()`; the dashed arrow is the indirect dependency
through the DirectXTK singletons.

---

## 3.4 The life cycle of a module

```cpp
virtual bool init();        // once, after all modules are constructed
virtual void update();      // every frame: change state (input, camera, UI)
virtual void preRender();   // every frame: prepare the frame
virtual void render();      // every frame: record draw commands
virtual void postRender();  // every frame: finish the frame
virtual bool cleanUp();     // once, before destruction
```

### Why both a constructor and `init()`?

The constructor runs when `Application` builds the list, when other modules may not exist yet.
`init()` runs only after **all** modules are constructed, so a module can safely call
`app->getD3D12()->getDevice()` there. `init()` also returns `bool`: if any module fails,
`Application::init` stops and the program exits cleanly.

### Why four per-frame phases?

Each phase runs on **all** modules before the next phase starts:

```cpp
for (Module* m : modules) m->update();
for (Module* m : modules) m->preRender();
for (Module* m : modules) m->render();
for (Module* m : modules) m->postRender();
```

This lets the engine guarantee things like "every module has updated before anyone draws" and
"the frame is open before anyone records commands", without any module knowing about the
others.

---

## 3.5 One frame, step by step

| Phase | Module | What happens |
|---|---|---|
| `update` | `ModuleCamera` | Reads mouse and keyboard, moves or rotates the camera, rebuilds view and projection |
| `update` | `ModuleEditor` | Starts a new ImGui frame and describes the "Scene" window |
| `preRender` | `D3D12Module` | Waits until this back buffer is free, resets the allocator and command list, transitions the back buffer to render target, clears colour and depth, sets viewport and scissor |
| `render` | `ModuleScene` | Records the quad draw, then queues the grid and axis and records the debug-draw lines |
| `render` | `ModuleEditor` | Records the ImGui draw commands |
| `postRender` | `D3D12Module` | Transitions the back buffer to present, closes the list, executes it, presents, signals the fence |

```mermaid
sequenceDiagram
    participant W as WndProc (WM_PAINT)
    participant A as Application
    participant C as ModuleCamera
    participant E as ModuleEditor
    participant D as D3D12Module
    participant S as ModuleScene
    participant G as GPU

    W->>A: update()
    A->>C: update() (input, matrices)
    A->>E: update() (ImGui window)
    A->>D: preRender() (wait, reset, clear)
    A->>S: render() (quad, grid, axis)
    A->>E: render() (ImGui)
    A->>D: postRender()
    D->>G: ExecuteCommandLists + Present + Signal
```

### A single owner of the frame

Only `D3D12Module` opens and closes the frame. The other modules **only record commands** into
the command list it lends them (`app->getD3D12()->getCommandList()`). They never reset, close
or execute it. This keeps all synchronisation in one place: if there is a GPU timing bug, there
is one file to read.

---

## 3.6 How modules find each other

Modules reach each other through the global `app`:

```cpp
ID3D12Device4* device = app->getD3D12()->getDevice();
const ModuleCamera* camera = app->getCamera();
```

`Application` keeps a typed pointer to every module that others need (`d3d12`, `resources`,
`shaderDescriptors`, `sampler`, `scene`, `camera`) next to the generic `std::vector<Module*>`
used for the loops. The getters return **non-owning** raw pointers.

Trade-offs of this design:

| Advantage | Cost |
|---|---|
| Simple: no constructor plumbing | Dependencies are not visible in constructor signatures |
| Modules can be reordered or added easily | Any file can reach any module; discipline is needed |
| A single, well-known access point | Hard to unit-test a module alone |

The alternative is **dependency injection**: pass `D3D12Module&` and friends to each module's
constructor. It is more explicit but more verbose. For an engine of this size the service
locator is the common choice.

---

## 3.7 Ownership map

| Object | Owner | Mechanism |
|---|---|---|
| `Application` | `wWinMain` | `new` / `delete` with the global `app` |
| Modules | `Application` | `new` in the constructor, `delete` in reverse order in the destructor |
| Keyboard, mouse, gamepad | `ModuleInput` | `std::unique_ptr` |
| Device, queue, swap chain, back buffers, depth buffer, fence | `D3D12Module` | `ComPtr` |
| Upload command allocator and list | `ModuleResources` | `ComPtr` |
| CBV/SRV/UAV heap | `ModuleShaderDescriptors` | `ComPtr` |
| Sampler heap | `ModuleSampler` | `ComPtr` |
| Vertex buffer, texture, root signature, PSO | `ModuleScene` | `ComPtr` |
| `DebugDrawPass` | `ModuleScene` | `std::unique_ptr` |
| `ImGuiPass` | `ModuleEditor` | `std::unique_ptr` |

The rule: an owner is always a `ComPtr`, a `unique_ptr`, or (for the modules) the
`Application` destructor; every raw pointer in the engine is a loan.

### Releasing GPU objects safely

GPU work is **asynchronous**: when the CPU finishes `postRender`, the GPU may still be drawing
that frame. Releasing a texture the GPU is reading would be undefined behaviour and usually a
device removal. The shutdown sequence avoids it:

1. `Application::cleanUp` calls `cleanUp` in reverse order.
2. `D3D12Module::cleanUp` calls `flush()`, which waits until the GPU has finished **everything**.
3. Only then are modules deleted and their `ComPtr` members released.

That is why the scene, sampler and descriptor modules have no `cleanUp`: by the time their
destructors run, the GPU is idle.

---

## 3.8 Adding a new module

1. Create `Folder/ModuleX.h` and `.cpp`, derive from `Module`, override only what you need.
2. Start the `.cpp` with `#include "Globals.h"` (the precompiled header).
3. In `Application.cpp`, `push_back` it **after** every module it depends on.
4. If other modules need it, add a typed pointer and a `const` getter in `Application.h`, and a
   forward declaration at the top.
5. Own its resources with `ComPtr` / `unique_ptr`, and only record into the shared command list
   during `render`.
