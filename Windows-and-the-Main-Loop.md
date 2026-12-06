# 2. Windows and the Main Loop

Before drawing anything, a Windows program needs a window and a way to react to the user.
All of this lives in `Source/Core/Engine.cpp`.

---

## 2.1 The entry point: `wWinMain`

A console program starts at `main`. A Windows GUI program (linker setting
`SubSystem: Windows`) starts at `wWinMain`:

```cpp
int APIENTRY wWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPWSTR lpCmdLine, int nCmdShow)
```

| Parameter | Meaning |
|---|---|
| `hInstance` | handle to this executable in memory; needed to load resources and register classes |
| `hPrevInstance` | always null; a leftover from 16-bit Windows |
| `lpCmdLine` | command line as a wide string |
| `nCmdShow` | how the window should be shown first (normal, minimized...) |

The `w` means **wide characters**: Windows uses UTF-16 (`wchar_t`, `L"text"` literals) in its
`...W` functions. That is why paths in the engine are written `L"Assets/texture.jpg"`.

### What `wWinMain` does

1. Loads the window title and class name from the resources (`Engine.rc`) with `LoadStringW`.
2. Registers the window class (`MyRegisterClass`).
3. Initializes COM with `CoInitialize`. DirectXTex needs it, because it decodes `.jpg` and
   `.png` files through **WIC**, which is a COM library.
4. Creates the window and the `Application` (`InitInstance`).
5. Runs the **message loop** until the window is closed.
6. Deletes the application and, in Debug, reports any DirectX objects that were never released.

---

## 2.2 Handles

Windows hands out **handles** instead of pointers: `HINSTANCE`, `HWND` (a window), `HANDLE`
(an event, a file...). A handle is an opaque number that identifies something the OS owns. You
pass it back to Windows functions, and you never look inside it.

The engine passes the `HWND` to the modules that need the window: D3D12 (to create the swap
chain on it), input (the mouse needs it), and the editor (ImGui needs it).

---

## 2.3 Window class and window

```cpp
WNDCLASSEXW wcex;
wcex.style = CS_HREDRAW | CS_VREDRAW;
wcex.lpfnWndProc = WndProc;           // the function that will receive the messages
wcex.hCursor = LoadCursor(nullptr, IDC_ARROW);
wcex.lpszClassName = szWindowClass;
RegisterClassExW(&wcex);
```

A **window class** is a template: it says which function handles messages for windows of this
kind. `CreateWindowW(szWindowClass, szTitle, WS_OVERLAPPEDWINDOW, ...)` then creates a real
window from it. `WS_OVERLAPPEDWINDOW` is the normal window with title bar, borders and the
minimize and maximize buttons.

`InitInstance` creates the window, creates `app = new Application(...)`, calls `app->init()`,
and then resizes the window to cover the monitor with `GetMonitorInfo` and `SetWindowPos`.

---

## 2.4 Messages and the message loop

Windows is **event driven**. The OS does not call your code whenever it likes; it puts
**messages** in a queue for your thread: "the mouse moved", "a key was pressed", "the window was
resized", "please repaint". The program pulls them in a loop:

```cpp
while (GetMessage(&msg, nullptr, 0, 0))
{
	if (!TranslateAccelerator(msg.hwnd, hAccelTable, &msg))
	{
		TranslateMessage(&msg);   // turns key presses into character messages
		DispatchMessage(&msg);    // calls WndProc with this message
	}
}
```

- `GetMessage` **waits** until a message is available, and returns 0 when it receives
  `WM_QUIT`, which ends the loop.
- `DispatchMessage` calls the window procedure, `WndProc`.

### `WndProc`: the window procedure

```cpp
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
```

A big `switch` on `message`. `wParam` and `lParam` carry data whose meaning depends on the
message. Messages the program does not handle go to `DefWindowProc`, which gives the default
behaviour (moving, resizing, closing).

The messages the engine handles:

| Message | What the engine does |
|---|---|
| any message | first offered to ImGui with `ImGui_ImplWin32_WndProcHandler`; if ImGui uses it, stop |
| `WM_ACTIVATE`, `WM_ACTIVATEAPP` | forwarded to DirectXTK `Keyboard` and `Mouse`, so they reset state when focus changes |
| mouse messages (`WM_MOUSEMOVE`, `WM_LBUTTONDOWN`, `WM_MOUSEWHEEL`, `WM_INPUT`...) | forwarded to `Mouse::ProcessMessage` |
| key messages (`WM_KEYDOWN`, `WM_KEYUP`, `WM_SYSKEYDOWN`, `WM_SYSKEYUP`) | forwarded to `Keyboard::ProcessMessage` |
| `WM_PAINT` | `app->update()`: **runs one frame** |
| `WM_SIZE` | pauses when minimized; otherwise calls `D3D12Module::resize()` |
| `WM_DESTROY` | `PostQuitMessage(0)`, which makes `GetMessage` return 0 |

`WM_SYSKEYDOWN` matters for the camera: **Alt** is a "system key", so Alt and keys pressed with
Alt arrive as `WM_SYSKEYDOWN`, not `WM_KEYDOWN`. Forwarding it is what makes Alt + left click
orbit work.

### How `WM_PAINT` becomes the game loop

Windows sends `WM_PAINT` when part of the window is **invalid** (needs repainting) and the
queue has nothing else. A normal program calls `BeginPaint`/`EndPaint`, which marks the window
as valid again. The engine **never validates the window**, so Windows keeps generating
`WM_PAINT` as soon as the queue is empty: one frame each time. Input messages are processed
first, then a frame is drawn, then again.

A common alternative is a `PeekMessage` loop, which processes all waiting messages and then
renders a frame without involving `WM_PAINT`:

```cpp
while (running)
{
	while (PeekMessage(&msg, nullptr, 0, 0, PM_REMOVE)) { /* translate, dispatch */ }
	app->update();
}
```

Both work. `WM_PAINT` has one nice side effect: while the user drags the window border,
Windows runs its own internal loop, and `WM_PAINT` keeps arriving inside it, so the engine
keeps rendering during the resize.

### Minimize and pause

When the window is minimized its client area is 0 × 0. A swap chain cannot have size zero, and
there is nothing to see anyway, so `WM_SIZE` with `SIZE_MINIMIZED` sets `paused`, and
`Application::update` skips all module calls while paused.

---

## 2.5 Input with DirectXTK

The engine does not interpret raw messages itself. It uses the **DirectXTK** `Keyboard` and
`Mouse` classes:

1. `ModuleInput` creates one `Keyboard`, one `Mouse` and one `GamePad` and owns them with
   `unique_ptr`. `mouse->SetWindow(hWnd)` tells the mouse which window it belongs to.
2. `WndProc` forwards messages to `Keyboard::ProcessMessage` and `Mouse::ProcessMessage`, which
   keep an internal state up to date.
3. Any code can read the current state:

```cpp
const Mouse::State mouse = Mouse::Get().GetState();      // x, y, buttons, scrollWheelValue
const Keyboard::State keyboard = Keyboard::Get().GetState(); // one bool per key: keyboard.W, keyboard.LeftShift...
```

`Keyboard` and `Mouse` are **singletons**: only one instance may exist, and the static `Get()`
returns it. That is why `ModuleCamera` reads input without holding a pointer to `ModuleInput`:
the dependency is real but indirect. `ModuleInput` must be created first, and it is the first
module in `Application`'s constructor.

### Polling versus events

The camera **polls**: each frame it asks "is W down right now?". This suits continuous actions
like movement. For one-shot actions, polling needs **edge detection**, which is what the focus
key does:

```cpp
const bool focusKeyDown = keyboard.F;
if (focusKeyDown && !focusKeyWasDown) { /* runs once per press */ }
focusKeyWasDown = focusKeyDown;
```

Without it, holding F would refocus every frame.

### Mouse deltas

The mouse reports an absolute position. The camera computes movement by remembering the last
position:

```cpp
const float deltaX = static_cast<float>(mouse.x - lastMouseX);
lastMouseX = mouse.x;
```

The wheel works the same way: `scrollWheelValue` is a running total, and one notch is
`WHEEL_DELTA` (120) units.

---

## 2.6 COM and `HRESULT`

DirectX is built on **COM** (Component Object Model), a Microsoft binary standard for objects.
What you need to know:

- You never `new` a COM object. A factory function creates it and writes an **interface
  pointer** to an out parameter:

  ```cpp
  HRESULT hr = D3D12CreateDevice(adapter.Get(), D3D_FEATURE_LEVEL_11_0, IID_PPV_ARGS(&device));
  ```

- **Interfaces** are named `I...` (`ID3D12Device4`). The number is a version: `ID3D12Device4`
  extends `ID3D12Device` with more methods. `IDXGISwapChain3` adds
  `GetCurrentBackBufferIndex`, which is why the engine converts the swap chain with `.As()`.
- `IID_PPV_ARGS(&ptr)` expands to two arguments: the interface ID (GUID) of the pointer's
  type and the pointer's address as `void**`. It keeps the two consistent.
- Objects are **reference counted**; `ComPtr` manages this (see [C++ Fundamentals](Cpp-Fundamentals)).
- Almost every function returns an **`HRESULT`**: a 32-bit code where negative means failure.
  Always test it with the macros:

  ```cpp
  if (FAILED(hr)) { LOG("Failed to create D3D12 device: 0x%08X", hr); return false; }
  ```

  Printing it as hex (`0x887A0005` is `DXGI_ERROR_DEVICE_REMOVED`, for example) lets you look the
  code up.

The engine checks every `HRESULT`, logs it with context and propagates failure as a `false`
return up to `Application::init`, which aborts start-up cleanly instead of crashing later.
