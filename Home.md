# Engine Wiki

This wiki explains **everything that is inside this engine**: the C++ it is written in, the
Windows and DirectX 12 APIs it talks to, the math behind the camera, and the graphics
engineering ideas that tie them together.

It is written as a course. Every concept is explained from first principles and then shown
**in the real code of this repository**, with the file where it lives. You do not need to know
DirectX to follow it, but you should be comfortable reading basic C++.

> The engine is the first assignment of the Game Engines course of the UPC master's degree:
> a textured quad at the origin, a grid, an axis, Unity-like camera controls, an ImGui window
> with FPS, toggles and four texture samplers, and mipmaps generated at load time.

## How to read this wiki

Read the pages in order the first time. Each one builds on the previous ones.

| # | Page | What you will learn |
|---|---|---|
| 1 | [C++ Fundamentals](Cpp-Fundamentals) | Headers, the preprocessor, classes, virtual functions, ownership, smart pointers, const-correctness, containers |
| 2 | [Windows and the Main Loop](Windows-and-the-Main-Loop) | `wWinMain`, window classes, the message loop, `WndProc`, COM and `HRESULT` |
| 3 | [Engine Architecture](Engine-Architecture) | Modules, their life cycle, the frame, who owns what |
| 4 | [DirectX 12 Fundamentals](DirectX12-Fundamentals) | Device, command queue/list/allocator, swap chain, descriptors, resources, barriers, fences |
| 5 | [The Graphics Pipeline](The-Graphics-Pipeline) | Input assembler, shaders, rasterizer, depth test, root signature, pipeline state object |
| 6 | [Math for 3D](Math-for-3D) | Vectors, matrices, model/view/projection, handedness, the camera math |
| 7 | [Textures, Sampling and Mipmaps](Textures-Sampling-and-Mipmaps) | Loading images, mip chains, uploading to the GPU, SRVs, samplers |
| 8 | [Debug Draw and ImGui](Debug-Draw-and-ImGui) | Immediate mode GUI, the editor window, the grid and axis |
| 9 | [Tooling, Build and Debugging](Tooling-Build-and-Debugging) | The Visual Studio project, shader compilation, debug layer, leak detection, formatting, releases |
| 10 | [Shared Data Headers](Shared-Data-Headers) | Constant buffer layout, padding, transforms, separating editor and GPU data |
| 11 | [Glossary](Glossary) | Every acronym and term in one place |

## The engine in one picture

```mermaid
flowchart LR
    Win[Windows message loop] -->|WM_PAINT| App[Application::update]
    App --> U[update: input, camera, editor UI]
    U --> PR[preRender: D3D12 opens the frame]
    PR --> R[render: scene + debug draw + ImGui record commands]
    R --> PO[postRender: D3D12 closes, executes and presents]
    PO --> Win
```

Every frame, Windows asks the window to paint. The `Application` then asks every module to
update its state, the D3D12 module opens a frame, the other modules record drawing commands,
and the D3D12 module sends them to the GPU and shows the image.

## Source layout

| Folder | Content |
|---|---|
| `Source/Core/` | Entry point (`Engine.cpp`), `Application`, `Module` interface |
| `Source/Platform/` | Input (`ModuleInput`) |
| `Source/Render/` | D3D12 device and frame, resources, descriptor heaps, samplers, debug draw |
| `Source/Scene/` | Scene (the quad) and camera |
| `Source/Editor/` | ImGui editor |
| `Source/Shaders/` | HLSL shaders, compiled to `.cso` at build time |
| `Source/3rdParty/` | External libraries (DirectXTex, DirectXTK, Dear ImGui, debug-draw, PIX) |
| `Game/` | Assets and runtime DLLs; the executable expects to run from a folder laid out like this one |
