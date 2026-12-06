# 8. Debug Draw and ImGui

Two libraries give the engine its tools: **debug-draw** for the grid and the axis, and
**Dear ImGui** for the editor window. Both follow the same idea, **immediate mode**: every frame
you describe what you want to see, and the library turns it into draw commands.

---

## 8.1 Immediate mode versus retained mode

| | Retained mode | Immediate mode |
|---|---|---|
| Example | Windows Forms, Qt, Unity's UI objects | Dear ImGui, debug-draw |
| You create | objects that persist (a `Button` object) | nothing; you call a function every frame |
| State lives | inside the widget objects | in **your** variables |
| Showing something | create it once, update it on change | call the function each frame you want it |
| Hiding it | destroy or hide the object | stop calling the function |

Immediate mode fits engines very well: the UI always shows the current value of your variables,
with no synchronisation code. That is exactly how the "Show grid" checkbox works:

```cpp
ImGui::Checkbox("Show grid", &settings.showGrid);   // reads and writes the bool directly
```

And how the grid uses it:

```cpp
if (settings.showGrid)
	dd::xzSquareGrid(-10.0f, 10.0f, 0.0f, 1.0f, dd::colors::LightGray);
```

---

## 8.2 Debug draw: the grid and the axis

`debug-draw` (`3rdParty/debug-draw/debug_draw.hpp`, public domain) is a **single-header**
library. It has an API to queue debug shapes (lines, grids, axes, boxes, spheres, text) and an
abstract **render interface** that the application implements for its own graphics API.

### Single-header libraries

The header contains both the declarations and the implementation, and the implementation is
enabled only where you define a macro **before** including it:

```cpp
// DebugDrawPass.cpp, the only file that does this
#define DEBUG_DRAW_IMPLEMENTATION
#include "Globals.h"
```

Every other file only sees the declarations. If two files defined the macro, the linker would
report duplicate symbols.

### How it is wired

- `DebugDrawPass` (`Render/DebugDrawPass.cpp`) implements `dd::RenderInterface` for D3D12. It
  owns line and point PSOs (with and without depth test), dynamic vertex buffers, and shaders
  compiled at runtime from strings.
- `ModuleScene` owns the `DebugDrawPass` through a `unique_ptr`.
- During `ModuleScene::render`:

  ```cpp
  dd::xzSquareGrid(-10.0f, 10.0f, 0.0f, 1.0f, dd::colors::LightGray); // 20×20 grid at y = 0, 1 unit cells
  dd::axisTriad(ddConvert(Matrix::Identity), 0.1f, 1.0f);             // X red, Y green, Z blue, length 1
  debugDraw->record(commandList, width, height, view, proj);          // builds the MVP and calls dd::flush()
  ```

`dd::` calls only **queue** shapes. `record` sets up the viewport and the view-projection matrix,
and `dd::flush()` turns the queue into vertex data and draw calls on the frame's command list.

The grid and the axis use the **depth-tested** line PSO, so the quad correctly hides the parts
behind it.

`ddConvert` reinterprets SimpleMath types as the library's `ddVec3`/`ddMat4x4`. This is safe only
because their memory layouts are identical (see [C++ Fundamentals](Cpp-Fundamentals), casts).

---

## 8.3 Dear ImGui

**Dear ImGui** (`3rdParty/imgui-docking`) is the standard immediate-mode GUI for engines and
tools. The engine uses the **docking** branch, which lets windows be docked into each other.

ImGui itself is platform-agnostic. Two **back ends** connect it to the system:

| Back end | File | Job |
|---|---|---|
| Win32 | `backends/imgui_impl_win32.cpp` | mouse, keyboard, cursor, DPI, window size |
| DX12 | `backends/imgui_impl_dx12.cpp` | font texture, its own PSO and root signature, vertex and index buffers, draw calls |

### Set-up (`ImGuiPass` constructor)

```cpp
ImGui::CreateContext();
io.ConfigFlags |= ImGuiConfigFlags_NavEnableKeyboard;
io.ConfigFlags |= ImGuiConfigFlags_DockingEnable;
ImGui::StyleColorsDark();
ImGui_ImplWin32_Init(hWnd);
ImGui_ImplDX12_Init(device, FRAMES_IN_FLIGHT, DXGI_FORMAT_R8G8B8A8_UNORM, nullptr, cpuFontHandle, gpuFontHandle);
io.Fonts->AddFontFromFileTTF("c:\\Windows\\Fonts\\segoeui.ttf", 18.0f);  // falls back to the default font
```

- `FRAMES_IN_FLIGHT` lets the DX12 back end keep one set of vertex buffers per frame in flight, so
  it never overwrites data the GPU is still reading (the same idea as the per-frame allocators).
- The back buffer format must match the swap chain.
- ImGui renders its **font atlas** into a texture and needs **one SRV** for it. `ModuleEditor::init`
  takes a slot from the shared `ModuleShaderDescriptors` heap and passes its CPU and GPU handles.
  Since only one CBV/SRV/UAV heap can be bound at a time, sharing the heap avoids switching heaps
  in the middle of the frame.

### Input

```cpp
// first line of WndProc
if (ImGui_ImplWin32_WndProcHandler(hWnd, message, wParam, lParam)) return true;
```

ImGui sees every message first. It also exposes whether it is **using** the input:

```cpp
if (!io.WantCaptureMouse) { /* camera may use the mouse */ }
if (focusKeyDown && !focusKeyWasDown && !io.WantCaptureKeyboard) { /* F focuses */ }
```

When the mouse is over an ImGui window, or a text field has focus, the camera ignores the input.
Otherwise, dragging a slider would also rotate the camera.

### The per-frame cycle

| When | Call | Where |
|---|---|---|
| `update` | `ImGui_ImplDX12_NewFrame`, `ImGui_ImplWin32_NewFrame`, `ImGui::NewFrame` | `ImGuiPass::startFrame` |
| `update` | build the UI: `Begin`, widgets, `End` | `ModuleEditor::drawSceneWindow` |
| `render` | `ImGui::Render()` (finalises vertex lists) | `ImGuiPass::record` |
| `render` | `ImGui_ImplDX12_RenderDrawData(drawData, commandList)` | `ImGuiPass::record` |

`ModuleEditor` is the **last** module, so its commands are recorded last and the UI is drawn on top
of the scene.

### The Scene window

```cpp
ImGui::Begin("Scene");
ImGui::Text("FPS: %.1f (%.2f ms)", app->getFPS(), app->getAvgElapsedMs());
ImGui::Separator();
ImGui::Checkbox("Show grid", &settings.showGrid);
ImGui::Checkbox("Show axis", &settings.showAxis);
if (ImGui::BeginCombo("Texture sampler", ModuleSampler::getTypeName(settings.samplerType)))
{
	for (UINT i = 0; i < static_cast<UINT>(ModuleSampler::Type::Count); ++i)
	{
		const ModuleSampler::Type type = static_cast<ModuleSampler::Type>(i);
		if (ImGui::Selectable(ModuleSampler::getTypeName(type), type == settings.samplerType))
			settings.samplerType = type;
	}
	ImGui::EndCombo();
}
ImGui::End();
```

- `Begin`/`End` delimit a window. Its position and size are saved to `imgui.ini` automatically,
  which is a per-user file and therefore ignored by git.
- `BeginCombo` returns `true` only while the drop-down is open, so the list is built only then.
- Looping over `Type::Count` means a new sampler type appears in the UI with no UI code changes.
- `getTypeName` is `static`, because a name does not depend on any instance.
- **FPS and milliseconds**: ms per frame is the more useful number for engineers, because it is
  linear. Going from 60 to 30 FPS adds 16.7 ms; going from 1000 to 970 FPS adds 0.03 ms.

### Editor ideas from the course

The course's editor toolset suggests these common windows:

- **Main menu bar** (`BeginMainMenuBar`): File > Quit, View > toggle windows, Help > About,
  Documentation, GitHub.
- **Console**: every `LOG` line in a scrolling list.
- **Configuration**: FPS and ms histograms (`PlotHistogram`), window and renderer options,
  hardware info.
- **Properties / inspector**: the selected object's transform and texture information.
- **About**: engine name, authors, libraries with versions, licence.

`ImGui::ShowDemoWindow()` shows every widget with its source code, and is the best reference.
