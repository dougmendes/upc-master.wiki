# Shared Data Headers

Rendering and editor code share three small headers, so each side can change without knowing the details of the other.

| Header | Content | Used by |
|---|---|---|
| `Source/Render/ShaderData.h` | Data sent to the GPU | Rendering |
| `Source/Scene/Transform.h` | Position, rotation and scale | Rendering and editor |
| `Source/Scene/LightSettings.h` | Light values | Rendering and editor |

## ShaderData: matching the HLSL layout

A constant buffer is copied to the GPU as raw bytes, so the C++ struct and the HLSL `cbuffer` must have the same layout. HLSL packs data in rows of **16 bytes**, and a variable cannot cross from one row to the next.

A `Vector3` takes 12 bytes, so a `float` fills the rest of the row:

```cpp
Vector3 lightDirection = Vector3::UnitX; // 12 bytes
float pad0 = 0.0f;                       // 4 bytes, completes the row
```

Without the padding, C++ would place the next `Vector3` at byte 12, while HLSL would read it from byte 16.

A `static_assert` checks the size at compile time:

```cpp
static_assert(sizeof(PerFrame) == 64, "PerFrame must match the HLSL cbuffer");
```

It only checks the size. Members in the wrong order still compile, so keep the same order as in the shader.

`hasDiffuseTex` is a `BOOL` (4 bytes) because a C++ `bool` takes 1 byte and an HLSL `bool` takes 4.

| Struct | Register | Size | Updated |
|---|---|---|---|
| `PerInstance` | `b1` | 176 bytes | For each mesh drawn |
| `PerFrame` | `b2` | 64 bytes | Once per frame |

`MaterialData` (48 bytes) is stored inside `PerInstance`.

## Transform: why not store a matrix?

The transform keeps position, rotation and scale separately, and `getMatrix()` builds the model matrix when it is needed.

Storing only the matrix would force the editor to decompose it to show the values. That can make angles jump near 90 degrees, and it loses the sign of a negative scale.

SimpleMath uses row vectors, so the operations apply from left to right:

```
scale -> rotate X -> rotate Y -> rotate Z -> translate
```

The rotation order must match ImGuizmo. `CreateFromYawPitchRoll` uses a different one, so the model would jump when the gizmo is used.

## LightSettings: why not use PerFrame directly?

`PerFrame` has padding and the camera position, which the editor does not need. `LightSettings` has only the editable values, and the renderer copies them into `PerFrame` every frame.