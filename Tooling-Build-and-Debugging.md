# 9. Tooling, Build and Debugging

This page covers everything around the code: how the project is built, how shaders are compiled,
how to find D3D12 errors and leaks, how the code is formatted, and how a release is produced.

---

## 9.1 The Visual Studio solution

```
Source/
  Engine.sln          the solution: Engine + DirectXTex
  Engine.vcxproj      the engine project (MSBuild XML)
  Engine.vcxproj.filters
  3rdParty/DirectXTex/DirectXTex_Desktop_2022_Win10.vcxproj
```

- **Solution dependency**: Engine depends on DirectXTex, so building Engine first builds
  `DirectXTex.lib`. That library is a build product and is not stored in git.
- **Configurations**: `Debug|x64` (no optimisation, debug layer, PIX markers, asserts) and
  `Release|x64` (optimised, `NDEBUG`, no debug layer). The assignment delivers Release.
- **Platform toolset**: the compiler version. Visual Studio 2022 is `v143`. The project must
  target it, because the assignment requires that it compiles with Visual Studio 2022.
- **Language standard**: C++20 (`stdcpp20`).

### Output folders

```xml
<OutDir>$(SolutionDir)build\out\$(Platform)\$(Configuration)\</OutDir>
<IntDir>$(SolutionDir)build\tmp\$(Platform)\$(Configuration)\</IntDir>
```

Executables and `.cso` files go to `build/out/x64/Release/`; object files go to `build/tmp/`. The
whole `build/` folder is in `.gitignore`.

### Include directories

```
.;3rdParty/WinPixEventRunTime/Include;3rdParty/ImGuizmo;3rdParty/DirectXTex;3rdParty/tinygltf;
3rdParty/imgui-docking;3rdParty/DirectXTK;3rdParty/debug-draw
```

`.` (the `Source` folder) is first, so engine headers are included by their path from `Source`:
`#include "Render/D3D12Module.h"`. Third-party headers are found by name: `#include "imgui.h"`.

### Linked libraries

| Library | Provides |
|---|---|
| `d3d12.lib` | `D3D12CreateDevice`, `D3D12SerializeRootSignature`, `D3D12GetDebugInterface` |
| `dxgi.lib` | `CreateDXGIFactory2`, `DXGIGetDebugInterface1` |
| `D3DCompiler.lib` | `D3DCompile`, used by debug-draw at runtime |
| `DirectXTex.lib` | texture loading and mip generation |
| `WinPixEventRuntime.lib` | PIX markers (Debug) |

### Post-build step

```
xcopy /y /d "$(ProjectDir)..\Game\WinPixEventRuntime.dll" "$(OutDir)"
```

Copies the PIX runtime DLL next to the executable. `/d` copies only if the source is newer.

### Precompiled header

`Globals.h` is the PCH: `Globals.cpp` creates it and every engine `.cpp` uses it as its first
include (see [C++ Fundamentals](Cpp-Fundamentals)). Third-party sources are compiled without it.

---

## 9.2 Shader compilation

`.hlsl` files are items of type `FxCompile` in the project:

| Setting | Value |
|---|---|
| Shader type | Vertex / Pixel |
| Shader model | 6.0 (compiled with `dxc`, the modern DirectX Shader Compiler) |
| Entry point | `main` |
| Output | `$(OutDir)%(Filename).cso` |

A shader syntax error is a **build error**, with file and line, like C++. At runtime,
`DX::ReadData(L"SceneVS.cso")` loads the bytecode from the current working directory.

---

## 9.3 Working directory and asset paths

The engine opens files with **relative paths**: `Assets/texture.jpg`, `SceneVS.cso`. Relative
paths are resolved from the **working directory**, which is not necessarily where the `.exe` is:

- When debugging from Visual Studio, the working directory is set to `Game/`, where `Assets/`
  lives.
- When the user double-clicks the `.exe`, it is the folder of the `.exe`.

So the release folder must put `Assets/`, the `.cso` files and the DLLs **beside the executable**.
Always test the packaged build by running it from its own folder, ideally on a PC without Visual
Studio.

---

## 9.4 Debug configuration tools

### D3D12 debug layer and info queue

Enabled in `D3D12Module` in Debug builds (see [DirectX 12 Fundamentals](DirectX12-Fundamentals)).
Messages appear in Visual Studio's **Output** window with `D3D12 ERROR:` or `D3D12 WARNING:`, and
the info queue breaks into the debugger on errors. **First rule of D3D12 debugging: read the
Output window.**

### Leak detection with `ReportLiveObjects`

At the end of `wWinMain`, in Debug:

```cpp
ComPtr<IDXGIDebug1> dxgiDebug;
if (SUCCEEDED(DXGIGetDebugInterface1(0, IID_PPV_ARGS(&dxgiDebug))))
	dxgiDebug->ReportLiveObjects(DXGI_DEBUG_ALL, DXGI_DEBUG_RLO_FLAGS(DXGI_DEBUG_RLO_SUMMARY | DXGI_DEBUG_RLO_IGNORE_INTERNAL));
```

After `delete app`, every D3D12/DXGI object should be released. Any object still alive is
listed in the Output window with its reference count: that is a leak, usually a `ComPtr` that
outlived its owner or a raw `AddRef` without a `Release`. A clean exit prints no live objects
besides the debug interface itself.

Naming resources (`heap->SetName(L"ImGui Descriptor Heap")`) makes these reports and graphics
captures much easier to read.

### PIX markers

```cpp
BEGIN_EVENT(commandList, "ImGui Pass");
...
END_EVENT(commandList);
```

**PIX** is Microsoft's GPU debugger and profiler. Markers group commands into named regions in a
capture, so you see "ImGui Pass" instead of hundreds of anonymous calls. The macros compile to
nothing in Release.

### Graphics debuggers

- **PIX on Windows**: capture a frame, inspect every command, resource state, texture (including
  each mip level), root parameter and pipeline state, and time the GPU work.
- **RenderDoc**: a similar free, cross-API tool.

Use them when the image is wrong but there are no debug layer errors.

---

## 9.5 Code formatting: clang-format

The repository has a `.clang-format` file at the root. Visual Studio reads it automatically
(Tools > Options > Text Editor > C/C++ > Code Style > Formatting), so **Ctrl+K, Ctrl+D** formats
the current file. The style: Microsoft base, tabs for indentation, 120 columns, left-aligned
pointers (`int* p`), includes not sorted (because `Globals.h` must stay first).

`Source/3rdParty/.clang-format` disables formatting for external libraries, so they stay
identical to upstream.

To format the whole engine from a terminal:

```powershell
Get-ChildItem Source -Recurse -Include *.h,*.cpp | Where-Object { $_.FullName -notmatch '3rdParty' } | ForEach-Object { & "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\Llvm\x64\bin\clang-format.exe" -i $_.FullName }
```

(adjust the path to your Visual Studio installation).

---

## 9.6 Git practices

- **Small commits with clear messages**, in the imperative: "Add sampler heap with four sampler
  combinations", not "changes".
- One logical change per commit: formatting, moves and behaviour changes in separate commits, so
  the history stays readable and each commit can be reverted alone.
- Never commit build output (`build/`), user settings (`*.user`, `.vs/`) or per-user files
  (`imgui.ini`). `.gitignore` handles this.

---

## 9.7 Making a release

The deliverable is a zip with this layout:

```
EngineName_v0.1/
├── EngineName/
│   ├── EngineName.exe
│   ├── SceneVS.cso
│   ├── ScenePS.cso
│   ├── *.dll           only the DLLs the exe needs
│   └── Assets/
│       └── texture.jpg
├── README.md
├── LICENCE.md
└── Licences/           the licence of every third-party library
```

Checklist:

1. Build **Release | x64**.
2. Copy only what the program needs: no `.pdb`, `.obj`, `.ilk`, `imgui.ini` or source code.
3. Run the packaged `.exe` from its own folder: the texture loads, the shaders load, and closing
   the window does not crash.
4. Test on a PC without Visual Studio if possible, to catch missing runtime DLLs.
5. Check the zip size limit.
6. Tag the commit with the version and publish the zip as a **GitHub Release**.

A GitHub Actions workflow triggered manually (`workflow_dispatch`) can do steps 1, 2, 5 and 6
automatically on a clean `windows-2022` machine. A clean build machine is also the best proof
that the project compiles with Visual Studio 2022.
