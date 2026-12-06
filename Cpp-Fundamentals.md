# 1. C++ Fundamentals

This page covers the C++ features the engine uses, why each one is there, and where to find it.
It assumes you know variables, functions, loops and basic classes.

---

## 1.1 How a C++ program is built

A C++ program is built in three stages:

1. **Preprocessor**: handles every line that starts with `#` (`#include`, `#define`, `#ifdef`).
   It works on text: `#include "X.h"` literally pastes the contents of `X.h` in place.
2. **Compiler**: turns each `.cpp` file, after preprocessing, into an **object file** (`.obj`).
   One `.cpp` plus everything it includes is a **translation unit**. Translation units are
   compiled independently and know nothing about each other.
3. **Linker**: joins all `.obj` files and the libraries (`.lib`) into the executable (`.exe`).
   It resolves calls made in one translation unit to functions defined in another.

This explains the split between **headers** (`.h`) and **sources** (`.cpp`):

- A header holds **declarations**: "this class exists and has these members".
- A source holds **definitions**: the bodies of the functions.
- Every `.cpp` that needs a class includes its header, so the compiler knows its shape.
  The linker later connects the calls to the single definition.

### `#pragma once`

Every header starts with `#pragma once`. It tells the preprocessor to include the file at most
once per translation unit, even if several headers include it. Without it, the same class would
be defined twice and the compiler would fail.

### Forward declarations

`Core/Application.h` does not include the headers of the modules. It only says:

```cpp
class D3D12Module;
class ModuleScene;
```

This is a **forward declaration**: "a class with this name exists". It is enough to declare
pointers and references to it (`D3D12Module* d3d12`), because every pointer has the same size.
It is **not** enough to call a method or create an instance; for that the full definition is
needed, so `Application.cpp` includes the real headers.

**Why it matters:** headers that include fewer headers compile faster, and a change in
`D3D12Module.h` does not force every file that includes `Application.h` to recompile.

### The precompiled header: `Globals.h`

Some headers are huge (`windows.h`, `d3d12.h`, `d3dx12.h`, ImGui) and almost every file needs
them. Compiling them again for every `.cpp` is slow. A **precompiled header** (PCH) is compiled
once, saved in binary form, and reused.

In this project:

- `Source/Globals.h` includes all the heavy, rarely changing headers.
- `Source/Globals.cpp` is the file marked **Create** in the project settings: it builds the PCH.
- Every other engine `.cpp` is marked **Use**, and **must include `Globals.h` as its first line**.

The third-party sources (ImGui, DirectXTK) are marked **Not Using**, because they do not include
`Globals.h`.

---

## 1.2 The preprocessor in practice

### Macros that configure the platform

```cpp
#define NOMINMAX   // stop windows.h from defining min/max macros that break std::min/std::max
#define INITGUID   // make the DirectX headers define the interface GUIDs instead of only declaring them
```

These must come **before** `#include <windows.h>`, because they change what the header produces.

### Conditional compilation

```cpp
#ifdef _DEBUG
#define USE_PIX 1
#else
#define USE_PIX 0
#endif
```

Visual Studio defines `_DEBUG` only in the Debug configuration. Code inside `#ifdef _DEBUG`
does not exist in the Release executable: it is not just skipped at runtime, it is never
compiled. The engine uses this for the D3D12 debug layer, the info queue, PIX markers and the
leak report, which are useful during development but cost performance.

### Variadic macros: `LOG`

```cpp
#define LOG(format, ...) log(__FILE__, __LINE__, format, __VA_ARGS__);
void log(const char file[], int line, const char* format, ...);
```

- `...` in a macro accepts any number of extra arguments; `__VA_ARGS__` pastes them.
- `__FILE__` and `__LINE__` are filled in by the compiler with the current file and line.
- So `LOG("Window size: %ux%u", w, h)` becomes
  `log("D3D12Module.cpp", 412, "Window size: %ux%u", w, h);`, and every message says where it
  came from, with no extra typing.

The format string follows `printf` rules: `%u` unsigned, `%d` int, `%f` float, `%s` C string,
`%ls` wide string (`wchar_t*`), `%08X` an `HRESULT` as 8 hex digits.

### Macros that disappear

```cpp
#if USE_PIX
#define BEGIN_EVENT(commandList, text) PIXBeginEvent(commandList, PIX_COLOR_DEFAULT, text)
#else
#define BEGIN_EVENT(commandList, text)
#endif
```

In Release the macro expands to nothing, so `BEGIN_EVENT(cmd, "ImGui Pass");` becomes an empty
statement with zero cost.

---

## 1.3 Classes, inheritance and virtual functions

### The `Module` interface

`Source/Core/Module.h` defines the base class of every engine system:

```cpp
class Module
{
public:
	virtual ~Module() {}

	virtual bool init() { return true; }
	virtual void update() {}
	virtual void preRender() {}
	virtual void render() {}
	virtual void postRender() {}
	virtual bool cleanUp() { return true; }
};
```

- **`virtual`** means the call is resolved **at runtime** from the real type of the object.
  `Application` holds a `std::vector<Module*>` and calls `(*it)->render()`. If the object is a
  `ModuleScene`, `ModuleScene::render` runs. This is **dynamic dispatch**, implemented with a
  hidden table of function pointers (the *vtable*) in each polymorphic class.
- The base versions are empty, so a module only overrides what it needs. `ModuleInput`
  overrides nothing; `ModuleSampler` overrides only `init`.
- **The virtual destructor is essential.** `Application` deletes modules through a
  `Module*`. Without `virtual ~Module()`, `delete` would run only the base destructor and the
  derived members (`ComPtr`s, `unique_ptr`s) would never be released: a leak, and formally
  undefined behaviour.

### `override`

```cpp
class ModuleScene : public Module
{
public:
	bool init() override;
	void render() override;
};
```

`override` asks the compiler to check that the function really overrides a virtual function of
the base. If you misspell it (`void Render() override;`) or get the signature wrong, it is a
compile error instead of a silent new function that is never called.

### Constructors with initializer lists and `explicit`

```cpp
D3D12Module::D3D12Module(HWND hwnd) : hwnd(hwnd) {}
explicit ModuleEditor(HWND hwnd);
```

- `: hwnd(hwnd)` initializes the member directly, before the constructor body runs.
- `explicit` forbids implicit conversions: without it, the compiler could silently turn an
  `HWND` into a `ModuleEditor` wherever one is expected. Single-argument constructors should
  usually be `explicit`.

### Default member initializers

```cpp
UINT frameIndex = 0;
HWND hwnd = nullptr;
float pitch = -XM_PIDIV4;
```

Values written next to the member declaration are used by every constructor. No member is ever
left uninitialized, which removes a whole class of bugs.

### Nested types

`ModuleScene::Settings` (a `struct` inside a class) and `ModuleSampler::Type` (an `enum class`
inside a class) keep names that belong to one class inside that class's scope.

---

## 1.4 Memory, ownership and lifetime

This is the most important topic for a C++ engine. Every object has **one owner** that decides
when it is destroyed. Everyone else only **borrows** it.

### Stack versus heap

- **Stack** objects (`D3D12_SAMPLER_DESC desc = {};`) are destroyed automatically at the end of
  their scope. Cheap and safe.
- **Heap** objects (`new Foo()`) live until someone calls `delete`. Forgetting it is a
  **leak**; calling it twice, or using the object after it, is a crash or worse.

### RAII: Resource Acquisition Is Initialization

The C++ answer to manual cleanup: wrap every resource in an object whose **destructor releases
it**. Since destructors run automatically, the resource is released automatically, even on early
returns. Everything below is RAII.

### `std::unique_ptr`: single owner

```cpp
std::unique_ptr<DebugDrawPass> debugDraw;                         // ModuleScene.h
debugDraw = std::make_unique<DebugDrawPass>(device, queue);       // ModuleScene.cpp
```

- It owns one heap object and `delete`s it in its destructor.
- It **cannot be copied** (two owners would delete twice), only **moved** (ownership transfer).
- `std::make_unique` creates the object and the pointer in one step; never write `new` by hand
  for it.
- Used for: the input devices in `ModuleInput`, `DebugDrawPass` in `ModuleScene`, `ImGuiPass` in
  `ModuleEditor`.

### `ComPtr`: shared ownership of COM objects

Every D3D12 and DXGI object (`ID3D12Device4`, `ID3D12Resource`...) is a **COM object**. COM
objects count their references: `AddRef()` increments, `Release()` decrements, and at zero the
object destroys itself. Calling these by hand is error-prone, so the engine uses
`Microsoft::WRL::ComPtr<T>` (aliased in `Globals.h` with `using Microsoft::WRL::ComPtr;`):

| Operation | Meaning |
|---|---|
| `ComPtr<ID3D12Device4> device;` | empty pointer |
| `IID_PPV_ARGS(&device)` | gives a creation function the interface ID and the address to write to |
| `device.Get()` | raw pointer, **borrowed**, no reference added |
| `device->Foo()` | call a method |
| `a = b;` | copy: both own it, the count goes up |
| `device.Reset()` | release now and become empty |
| `swapChain1.As(&swapChain)` | ask the object for another interface (`QueryInterface`) |
| destructor | calls `Release()` automatically |

### Raw pointers mean "borrowed"

The engine's rule: **a raw pointer never owns**.

```cpp
ID3D12Device4* getDevice() const { return device.Get(); }   // D3D12Module.h
D3D12Module* getD3D12() const { return d3d12; }              // Application.h
```

`getDevice()` lends the device; the caller must not release it and must not keep it longer than
`D3D12Module` lives. This rule is easy to check: whenever you see `ComPtr` or `unique_ptr`,
that is the owner; a raw pointer is always a loan.

The one exception in the code is `Application`, which creates the modules with `new` and
deletes them by hand in its destructor, in reverse order. A `std::vector<std::unique_ptr<Module>>`
would express the same thing with RAII.

### The Rule of Zero

If a class only holds members that already manage themselves (`ComPtr`, `unique_ptr`,
`std::vector`), it needs **no** destructor, copy constructor or assignment operator of its own:
the compiler-generated ones do the right thing. `ModuleSampler`, `ModuleShaderDescriptors` and
`ModuleResources` are like this.

### `unique_ptr` to an incomplete type

`ModuleScene.h` only forward-declares `DebugDrawPass`, yet holds a `unique_ptr<DebugDrawPass>`.
The destructor of `unique_ptr` must call `delete`, and `delete` needs the **full** type. That is
why the header declares the destructor and the source defines it:

```cpp
// ModuleScene.h
~ModuleScene() override;

// ModuleScene.cpp, after #include "Render/DebugDrawPass.h"
ModuleScene::~ModuleScene() = default;
```

`= default` means "the compiler-generated body", but generated **here**, where `DebugDrawPass`
is complete. `ModuleEditor` does the same with `ImGuiPass`. This is the standard way to combine
forward declarations with `unique_ptr`.

### Destruction order matters

GPU objects must not be released while the GPU still uses them. The engine handles this by
ordering:

1. `Application::~Application` calls `cleanUp()` on modules **in reverse order**.
2. `D3D12Module::cleanUp` first calls `flush()`, which waits until the GPU is idle.
3. Then modules are deleted in reverse order, and their `ComPtr` members release safely.

---

## 1.5 `const`-correctness

`const` is a promise checked by the compiler: "this will not be modified".

### `const` member functions

```cpp
float getFPS() const { ... }
D3D12_GPU_DESCRIPTOR_HANDLE getGPUHandle(Type type) const;
```

A `const` after the parameter list means the method does not modify the object. Only `const`
methods can be called through a `const` reference or pointer, such as
`const ModuleCamera* camera = app->getCamera();` in `ModuleScene::render`.

### `const` references

```cpp
const Matrix& getView() const { return view; }
void focus(const Vector3& center, float radius);
```

- Passing a `Matrix` (64 bytes) **by value** copies it. Passing it by `const&` passes an address
  and promises not to change it: no copy, no risk.
- Small types (`float`, `UINT`, pointers, handles) are passed by value; copying them is as cheap
  as passing an address.
- Returning `const Matrix&` lets the caller read the camera's matrix without copying it.

### `const` locals

```cpp
const float deltaTime = static_cast<float>(app->getElapsedMilis()) * 0.001f;
const Mouse::State mouse = Mouse::Get().GetState();
```

Marking locals `const` documents that they never change and prevents accidental reassignment.

### `constexpr` and `static constexpr`

```cpp
static constexpr float FIELD_OF_VIEW = XM_PIDIV4;
static constexpr UINT MAX_DESCRIPTORS = 256;
constexpr UINT samplerCount = static_cast<UINT>(Type::Count);
```

- `constexpr` means the value is known **at compile time**. It can size arrays and be used in
  `static_assert`, and costs nothing at runtime.
- `static` inside a class means one value shared by the class, not one per object.
- These replace "magic numbers" with named constants.

### `static_assert`

```cpp
static_assert(_countof(samplers) == samplerCount, "Sampler descriptors must match ModuleSampler::Type");
```

A check that runs **at compile time**. If someone adds a fifth sampler type and forgets its
descriptor, the build fails with that message instead of the program reading garbage.

---

## 1.6 Types and casts

### `enum class`

```cpp
enum class Type : UINT { LinearWrap, LinearClamp, PointWrap, PointClamp, Count };
```

Compared with a plain `enum`:

- Values are scoped: you write `Type::LinearWrap`, so names do not leak or collide.
- No implicit conversion to `int`: you must write `static_cast<UINT>(type)`, so mixing enums
  with numbers is always visible.
- `: UINT` fixes the underlying type.
- The trailing `Count` is a common idiom: it equals the number of real values and is used to
  loop over them and size arrays.

### The four C++ casts

| Cast | Use | Example in the engine |
|---|---|---|
| `static_cast` | normal, checked conversions between related types | `static_cast<float>(windowWidth)` |
| `reinterpret_cast` | reinterpret raw bits as another type; dangerous | `ddConvert` in `Globals.h`; `reinterpret_cast<void**>(&pData)` for `Map` |
| `const_cast` | remove `const`; almost never correct | not used |
| `dynamic_cast` | checked downcast with runtime type info | not used |

C-style casts like `(HWND)hWnd` try all of them silently; prefer the named casts, which state
the intent and are easy to search.

`ddConvert` reinterprets a SimpleMath `Vector3` as the debug-draw library's `ddVec3`. It works
because both are three consecutive `float`s with the same layout. That assumption is what makes
`reinterpret_cast` dangerous: the compiler cannot check it for you.

### Fixed-size integer types

`uint64_t`, `uint8_t` (from `<cstdint>`) and Windows' `UINT`, `UINT64`, `BYTE` say exactly how
many bits a value has. GPU APIs care about this, because structures must match byte for byte
what the driver expects.

### `auto`

```cpp
for (auto it = modules.rbegin(); it != modules.rend(); ++it)
```

`auto` lets the compiler deduce the type. Use it when the type is long and obvious from the
right-hand side (iterators), not to hide important types.

---

## 1.7 Standard library containers

Choosing the right container is part of the grading. The engine uses:

| Container | Where | Why this one |
|---|---|---|
| `std::vector<Module*>` | `Application::modules` | Dynamic size, contiguous memory, fast in-order iteration. The engine iterates over it four times per frame. |
| `std::array<uint64_t, 30>` | `Application::TickList` | Size known at compile time; no heap allocation. A **ring buffer** of the last 30 frame times. |
| `std::vector<D3D12_SUBRESOURCE_DATA>` | `ModuleResources::createTextureFromFile` | Size known only at runtime (number of mips); `reserve` allocates once. |
| `std::vector<uint8_t>` | shader bytecode from `DX::ReadData` | A blob of bytes whose size depends on the file. |
| C arrays `T x[N]` | `backBuffers[FRAMES_IN_FLIGHT]`, `vertices[]` | Fixed size, local or member, and passed to C APIs as pointer + count. |

Rules of thumb:

- **`std::vector` is the default.** Contiguous memory is friendly to the CPU cache.
- **`std::array`** when the size is a compile-time constant.
- `std::list` and `std::map` scatter nodes in memory and are rarely the right choice for
  per-frame data.
- Call `reserve(n)` when you know how many elements will be added, to avoid repeated
  reallocations.

### The FPS ring buffer

```cpp
tickSum -= tickList[tickIndex];     // forget the oldest sample
tickSum += elapsedMilis;            // add the newest
tickList[tickIndex] = elapsedMilis;
tickIndex = (tickIndex + 1) % MAX_FPS_TICKS;
```

A running sum over the last 30 frames, updated in O(1). The average frame time is
`tickSum / 30`, and FPS is `1000 * 30 / tickSum`. Averaging stops the number from jittering
every frame.

### `_countof`

`_countof(array)` (MSVC) gives the number of elements of a C array at compile time. It is used
everywhere an API wants a count: `_countof(lists)`, `_countof(inputLayout)`. `std::size` is the
standard equivalent.

---

## 1.8 Other modern C++ features in the code

### Range-based `for`

```cpp
for (const D3D12_SAMPLER_DESC& sampler : samplers)
for (const Vertex& vertex : vertices)
```

Iterates over every element. `const&` avoids copying each one.

### `std::move`

```cpp
image = std::move(mipChain);
```

`DirectX::ScratchImage` owns a big pixel buffer. `std::move` **transfers** the buffer from
`mipChain` to `image` instead of copying megabytes. After the move, `mipChain` is empty but
valid.

### `std::chrono`

```cpp
std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch()).count();
```

The standard, type-safe way to measure time. `steady_clock` is usually preferred for frame
timing because it never jumps when the system clock is adjusted.

### `std::filesystem`

```cpp
std::filesystem::path(filePath).extension().wstring();
```

Portable path handling: the texture loader uses it to read the extension and choose a decoder.

### `std::clamp`, `std::min`, `std::max`

`ModuleCamera::rotate` clamps the pitch with `std::clamp(value, low, high)`. These only work
because `NOMINMAX` stops `windows.h` from defining `min` and `max` as macros.

### Anonymous namespaces

```cpp
namespace
{
struct Vertex { Vector3 position; Vector2 uv; };
}
```

Anything inside `namespace { }` is visible **only in that `.cpp`**. It is the modern replacement
for `static` free functions: `makeSamplerDesc` in `ModuleSampler.cpp` and `Vertex` in
`ModuleScene.cpp` cannot clash with something of the same name elsewhere.

### `using namespace` and `using` aliases

`Globals.h` has `using namespace DirectX;` and `using namespace DirectX::SimpleMath;`, so code
writes `Vector3` instead of `DirectX::SimpleMath::Vector3`. It is convenient but pulls many names
into every file; never put `using namespace std;` in a header.

### Global variables and `extern`

```cpp
extern Application* app;      // Application.h: declares that it exists somewhere
Application* app = nullptr;   // Engine.cpp: defines it, exactly once
```

`extern` lets every module reach the application (`app->getD3D12()`) without passing it
around. It is a simple **service locator**. The trade-off: dependencies are hidden, since any
file can reach any module.

### Bit tricks: `alignUp`

```cpp
inline size_t alignUp(size_t value, size_t alignment)
{
	return (value + alignment - 1) & ~(alignment - 1);
}
```

Rounds `value` up to the next multiple of `alignment`, which **must be a power of two**.
Example with 256: `alignUp(300, 256)` gives `(300 + 255) & ~255` = `512`. GPUs require many sizes
to be aligned like this, such as constant buffers to 256 bytes.

### `inline` functions in headers

Functions defined in a header (`alignUp`, `ddConvert`) are marked `inline` so that each
translation unit can contain a copy without the linker reporting "multiple definitions".
Member functions defined inside the class body (`getFPS`) are implicitly `inline`.
