# 6. Math for 3D

This page covers the math the engine uses: vectors, matrices, the transformation chain from a
vertex to a pixel, and the camera. The engine uses **DirectXMath** through the friendlier
**SimpleMath** wrapper from DirectXTK (`Vector2`, `Vector3`, `Matrix`).

---

## 6.1 Coordinate system

SimpleMath, and so this engine, uses a **right-handed** coordinate system:

- **+X** points right
- **+Y** points up (`Vector3::Up`)
- **+Z** points **towards the viewer**, so the camera looks along **-Z** by default (`Vector3::Forward` is `(0, 0, -1)`)

Hold your right hand with the thumb along +X and the index finger along +Y: your middle finger
points along +Z. Direct3D itself does not impose a handedness; it only cares about clip space.
The choice is made by the functions that build the view and projection matrices
(`CreateLookAt` and `CreatePerspectiveFieldOfView` are right-handed in SimpleMath).

The grid is drawn on the **XZ plane** (the floor, `y = 0`). The axis triad shows X in red, Y in
green and Z in blue.

---

## 6.2 Vectors

A `Vector3` is a direction or a position.

| Operation | Code | Meaning |
|---|---|---|
| Length | `v.Length()` | size of the vector, `sqrt(x² + y² + z²)` |
| Normalize | `v.Normalize()` | same direction, length 1 |
| Dot product | `a.Dot(b)` | `|a||b|cos(θ)`: 1 parallel, 0 perpendicular, -1 opposite (for unit vectors) |
| Cross product | `a.Cross(b)` | a vector perpendicular to both; its direction follows the right-hand rule |
| Scale | `v * s` | same direction, length times `s` |

Used in the camera:

```cpp
Vector3 right = forward.Cross(Vector3::Up);   // perpendicular to forward and up: the camera's right
right.Normalize();
```

```cpp
if (direction != Vector3::Zero)
{
	direction.Normalize();   // so W + D is not faster than W alone (length √2 instead of 1)
	position += direction * MOVE_SPEED * speedMultiplier * deltaTime;
}
```

### Delta time

Moving by `MOVE_SPEED * deltaTime` per frame gives **units per second** regardless of the frame
rate. At 60 FPS, `deltaTime ≈ 0.0167`; at 144 FPS it is about 0.0069; the camera covers the same
distance per second either way. Without `deltaTime`, a faster PC would move the camera faster.

---

## 6.3 Matrices and transformations

A 4×4 matrix can represent any combination of **translation**, **rotation** and **scale** (and
projection). Applying a transformation is a multiplication.

### Homogeneous coordinates

A 3D point becomes a 4D vector `(x, y, z, 1)`; a direction becomes `(x, y, z, 0)`. The fourth
component `w` lets a 4×4 matrix **translate** points (`w = 1` picks up the translation row) while
leaving directions unchanged (`w = 0` ignores it). That is why the vertex shader writes
`float4(position, 1.0f)`.

### Row vectors and multiplication order

DirectXMath and SimpleMath use **row vectors**: a point is multiplied on the **left** of a matrix,
`v' = v * M`. Transformations then apply **left to right**:

```cpp
const Matrix mvp = model * view * proj;   // first model, then view, then projection
```

So `v * model * view * proj` takes a vertex through each space in reading order.

### Why `Transpose()` before sending to the shader

```cpp
const Matrix mvp = (model * view * proj).Transpose();
```

Matrices are 16 floats in memory, and there are two ways to lay them out:

- SimpleMath stores them **row-major**: the first 4 floats are the first row.
- HLSL, by default, reads matrices in constant buffers as **column-major**: the first 4 floats
  are the first column.

If the CPU sent the matrix as it is, the shader would see its **transpose**. Transposing on the
CPU first cancels that out, so the shader sees the same matrix the CPU built, and
`mul(float4(position, 1), mvp)` (row vector on the left, as on the CPU) gives the same result.

> Alternatives: declare `row_major float4x4 mvp;` in HLSL, or keep the matrix as it is and
> write `mul(mvp, v)` in the shader. All three are correct; what matters is being consistent.

---

## 6.4 The transformation chain

```mermaid
flowchart LR
    O[Object space<br/>vertex as modelled] -->|Model| W[World space<br/>placed in the scene]
    W -->|View| V[View space<br/>relative to the camera]
    V -->|Projection| C[Clip space<br/>x, y, z, w]
    C -->|divide by w| N[NDC<br/>-1..1, 0..1]
    N -->|viewport| S[Screen<br/>pixels]
```

### Model matrix: object → world

Places the object in the world. The quad is at the origin with no rotation or scale, so the
model matrix is `Matrix::Identity`. A moving object would use
`Matrix::CreateScale(s) * Matrix::CreateFromQuaternion(q) * Matrix::CreateTranslation(t)`:
scale, then rotate, then translate.

### View matrix: world → camera

Moves the whole world so that the camera is at the origin looking down -Z. It is the **inverse**
of the camera's own transform.

```cpp
view = Matrix::CreateLookAt(position, position + getForward(), Vector3::Up);
```

`CreateLookAt(eye, target, up)` builds it from the camera position, a point it looks at, and
which way is up.

### Projection matrix: camera → clip space

```cpp
projection = Matrix::CreatePerspectiveFieldOfView(FIELD_OF_VIEW, aspect, NEAR_PLANE, FAR_PLANE);
```

A **perspective** projection makes distant things smaller. It defines a **frustum**, a pyramid
with its tip cut off, and everything inside it becomes visible:

| Parameter | Value | Meaning |
|---|---|---|
| `FIELD_OF_VIEW` | π/4 (45°) | **vertical** opening angle |
| `aspect` | width / height | stretches the horizontal angle to match the window |
| `NEAR_PLANE` | 0.1 | anything nearer is clipped |
| `FAR_PLANE` | 1000 | anything farther is clipped |

The projection stores the view-space depth in `w`. The rasterizer's **divide by w** is what
produces perspective.

### Why the image never deforms

If the aspect ratio in the projection differs from the window's, circles become ellipses. The
camera computes `aspect` **every frame** from the current window size:

```cpp
const float aspect = static_cast<float>(d3d12->getWindowWidth()) / static_cast<float>(d3d12->getWindowHeight());
```

`D3D12Module::resize` updates those sizes and the back buffers, and the viewport is reset every
frame, so after a resize the projection, the back buffer and the viewport always agree. Because
the vertical FOV is fixed, a wider window shows **more** of the scene horizontally instead of
stretching it (known as "Hor+").

### Depth precision

The depth buffer is not linear: most precision is near the near plane. The ratio far/near
(here 10 000) decides how precise distant depth is. A near plane that is too small causes
**z-fighting**, where two surfaces flicker through each other. 0.1 and 1000 are safe values for
this scene.

---

## 6.5 The camera

The camera (`Source/Scene/ModuleCamera.cpp`) is described by a **position** and two angles:

- **yaw**: rotation around the world Y axis (looking left and right)
- **pitch**: rotation up and down

### From angles to a direction

```cpp
Vector3 ModuleCamera::getForward() const
{
	const float cosPitch = std::cos(pitch);
	return Vector3(std::sin(yaw) * cosPitch, std::sin(pitch), -std::cos(yaw) * cosPitch);
}
```

This converts spherical angles to a unit vector. With `yaw = 0, pitch = 0` it gives `(0, 0, -1)`,
looking down -Z. Increasing yaw turns towards +X. `cos(pitch)` shrinks the horizontal part as
the camera looks up or down, so the vector always has length 1.

### Free look (right mouse button)

```cpp
yaw += deltaX * ROTATION_SPEED;
pitch = std::clamp(pitch - deltaY * ROTATION_SPEED, -MAX_PITCH, MAX_PITCH);
```

Mouse movement in pixels becomes radians. Pitch is clamped to just under ±90° (1.55 rad):
looking exactly straight up would make forward parallel to `Vector3::Up`, the cross product used
for `right` would be zero, and `CreateLookAt` would break. This is a mild form of **gimbal lock**,
and the clamp avoids it.

Storing yaw and pitch (**Euler angles**) is simple and ideal for an FPS-style camera that never
rolls. Cameras that need arbitrary orientations use **quaternions**, which have no gimbal lock
and interpolate smoothly.

### The target

The camera stores a **target**: a point in the world it orbits around and zooms towards.

```cpp
Vector3 target = Vector3::Zero;   // the quad is at the origin
```

The target only changes when the user presses **F** (focus). Walking with WASD or looking around
with the right mouse button does not move it, so orbiting always circles the object, as in Unity.
Storing only a *distance* and recomputing the pivot as "the point in front of the camera" would be
simpler, but that point travels with the camera and the orbit would drift away from the object.

### Pointing at a point: `lookAt`

To turn the camera towards a point, invert the formula of `getForward()`:

```cpp
void ModuleCamera::lookAt(const Vector3& point)
{
	Vector3 direction = point - position;
	direction.Normalize();
	yaw = std::atan2(direction.x, -direction.z);
	pitch = std::clamp(std::asin(direction.y), -MAX_PITCH, MAX_PITCH);
}
```

- `forward.y = sin(pitch)`, so `pitch = asin(y)`.
- `forward.x / -forward.z = sin(yaw) / cos(yaw) = tan(yaw)`, so `yaw = atan2(x, -z)`. `atan2`
  looks at the signs of both arguments and returns the angle in the correct quadrant, which
  `atan(x / -z)` cannot do.
- The pitch is clamped with the same limit as free look.

### Orbit (Alt + left mouse button)

Orbiting means rotating around the target while keeping the same distance:

```cpp
const float distance = Vector3::Distance(position, target); // 1. current distance to the target
lookAt(target);                                             // 2. face the target
rotate(deltaX, deltaY);                                     // 3. change the angles with the mouse
position = target - getForward() * distance;                // 4. step back from the target along the new forward
```

Step 2 matters when the user has looked away: the camera turns back to the object before
orbiting. After step 4, `forward` points at the target, so the object stays in the centre of the
screen. Because the view is built from `position` and `forward`, nothing else is needed.

### Zoom (mouse wheel)

```cpp
const Vector3 forward = getForward();
float step = amount * ZOOM_STEP;

const float distanceAhead = (target - position).Dot(forward);
if (distanceAhead > 0.0f)
	step = std::min(step, std::max(distanceAhead - MIN_TARGET_DISTANCE, 0.0f));
position += forward * step;
```

Zoom moves the camera along its forward vector. The **dot product** with the unit `forward` is
the length of the projection of `target - position` on the view direction: how far ahead the
target is. If it is ahead, the step is limited so the camera stops `MIN_TARGET_DISTANCE` before
it and never crosses it. If the target is behind or beside the camera, there is nothing to cross
and zoom is free. Zooming out uses a negative step, which `std::min` never limits.

### Focus (F)

Focus frames the object's **bounding sphere** (centre and radius) so it fits on screen:

```cpp
target = center;
const float distance = radius / std::sin(FIELD_OF_VIEW * 0.5f);
position = target - getForward() * distance;
```

Geometry: a sphere of radius `r` seen from distance `d` just touches the edges of a cone with half
angle `θ` when `sin(θ) = r / d`. So `d = r / sin(fov / 2)`. The camera keeps its direction, moves
to that distance from the centre, and the centre becomes the new target, so a following orbit
circles the object.

```
          camera
           /|\
          / | \     half angle = fov/2
         /  |  \
        /   d   \
       /    |    \
      (     •     )  ← sphere of radius r
```

The quad's bounding radius is computed once from its vertices
(`max(vertex.position.Length())`, which is √2 for corners at ±1) and its centre is the origin.
