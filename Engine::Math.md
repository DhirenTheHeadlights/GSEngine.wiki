# GSEngine Physics Math Module

## Quantities & Units

The GSEngine physics math module introduces a powerful type-safe system for working with physical quantities and units. This system helps prevent errors from mixing incompatible units and enables expressive, readable code for physics, simulation, and graphics applications.

### Overview

A **quantity** in GSEngine is a value with an associated physical meaning (e.g., length, time, mass, force) and a concrete unit (e.g., meters, seconds, kilograms, newtons). The math module provides:
- Strongly-typed quantities for all major physical dimensions.
- Arithmetic and comparison operations between compatible quantities.
- Automatic unit conversion and formatting.
- Compile-time dimension checking, preventing invalid operations.

### Core Concepts

#### Dimensions

Physical dimensions are tracked at compile-time using three base quantities: length (L), time (T), and mass (M). Complex quantities are defined by combining these exponents.

For example:
- Length: `dim<1, 0, 0>`
- Time: `dim<0, 1, 0>`
- Mass: `dim<0, 0, 1>`
- Velocity: `dim<1, -1, 0>`
- Force: `dim<1, -2, 1>`

#### Quantity Types

Each physical concept (like length, force, energy) has its own type, e.g.:
- `length` — meters, kilometers, etc.
- `time` — seconds, minutes, etc.
- `mass` — kilograms, grams, etc.
- `force` — newtons, pounds-force, etc.
- `energy` — joules, calories, etc.
- `velocity`, `acceleration`, `torque`, `power`, etc.

All quantities are derived from a generic template that ensures type-safety and proper unit conversions.

#### Units

Each quantity type defines all supported units, using standard ratios for conversions. Examples:
- Length: meters (`m`), kilometers (`km`), centimeters (`cm`), feet (`ft`), inches (`in`)
- Mass: kilograms (`kg`), grams (`g`), pounds (`lb`)
- Time: seconds (`s`), milliseconds (`ms`), hours (`hr`)
- Force: newtons (`N`), pounds-force (`lbf`)
- Energy: joules (`J`), kilojoules (`kJ`), calories (`cal`), kilocalories (`kcal`)
- Velocity: meters per second (`m/s`), kilometers per hour (`km/h`), miles per hour (`mph`)
- Angle: radians (`rad`), degrees (`deg`)
- ...and more

### Example Usage

```cpp
using namespace gse;

// Constructing quantities with units
length my_length = meters(10.0f);        // 10 meters
length another_length = kilometers(0.5f); // 0.5 kilometers

time duration = seconds(5.0f);           // 5 seconds
mass object_mass = kilograms(2.0f);      // 2 kg

force applied_force = newtons(15.0f);    // 15 N

// Adding quantities (must have the same dimension)
length total = my_length + another_length;

// Converting between units
float len_in_meters = total.as<meters>();    // value in meters
float len_in_feet = total.as<feet>();        // value in feet

// Multiplying quantities to create new dimensions
force f = object_mass * meters_per_second_squared(9.8f);  // F = m * a
energy e = f * my_length;                    // Work = Force * Distance

// Formatting and printing
std::println("Total length: {}", total); // "Total length: 510 m"
std::println("Force: {}", applied_force); // "Force: 15 N"

// Arithmetic with scalars
length double_length = my_length * 2.0f;
time half_duration = duration / 2.0f;

// Negative and absolute values
length neg = -my_length;
length abs_val = abs(neg);

// Comparisons and assignment
if (my_length > length(5.0f)) { /* ... */ }
total += meters(5.0f);
```

### Supported Quantity Types

| Type                 | Example Units                | Dimension (L, T, M) |
|----------------------|-----------------------------|---------------------|
| `angle`              | rad, deg                    | (0, 0, 0)           |
| `length`             | m, km, cm, ft, in           | (1, 0, 0)           |
| `time`               | s, ms, hr                   | (0, 1, 0)           |
| `mass`               | kg, g, lb, oz               | (0, 0, 1)           |
| `inverse_mass`       | 1/kg                        | (0, 0, -1)          |
| `force`              | N, lbf                      | (1, -2, 1)          |
| `energy`             | J, kJ, cal, kcal            | (2, -2, 1)          |
| `torque`             | N-m, lbf-ft                 | (2, -2, 1)          |
| `power`              | W, kW, hp                   | (2, -3, 1)          |
| `inertia`            | kg-m², lb-ft²               | (2, 0, 1)           |
| `velocity`           | m/s, km/h, mph              | (1, -1, 0)          |
| `acceleration`       | m/s²                        | (1, -2, 0)          |
| `angular_velocity`   | rad/s, deg/s                | (0, -1, 0)          |
| `angular_acceleration`| rad/s², deg/s²             | (0, -2, 0)          |

### Arithmetic & Semantics

- Only quantities with matching dimensions can be added or subtracted.
- Multiplication and division follow physical laws, producing new quantity types.
- You can multiply/divide quantities by scalars.
- Unit conversions are handled automatically and safely.
- All operations are checked at compile time for correctness.

---

## Vectors & Vector Math

### Overview

The vector subsystem in GSEngine provides efficient, type-safe fixed-size vectors for both unitless types (e.g., `float`, `int`) and for physical quantities (e.g., `length`, `velocity`). This enables you to represent points, directions, and physical states in N-dimensional space with correct semantics and compile-time dimensional analysis.

Vectors are designed to:
- Support any element type, including unitless and quantity types.
- Be dimension-agnostic (`vec2`, `vec3`, `vec4`, etc.).
- Provide a consistent API for construction, access, and arithmetic.
- Interoperate with quantities for unit correctness.
- Use SIMD acceleration where possible for performance.

### Unitless Vector Type Aliases

GSEngine provides convenient aliases for the most common unitless vector types:

| Type                  | Underlying Type      | Description                |
|-----------------------|---------------------|----------------------------|
| `unitless::vec2`      | `float`             | 2D vector (float)          |
| `unitless::vec3`      | `float`             | 3D vector (float)          |
| `unitless::vec4`      | `float`             | 4D vector (float)          |
| `unitless::vec2i`     | `int`               | 2D vector (int)            |
| `unitless::vec3i`     | `int`               | 3D vector (int)            |
| `unitless::vec4i`     | `int`               | 4D vector (int)            |
| `unitless::vec2u`     | `unsigned int`      | 2D vector (unsigned int)   |
| `unitless::vec3u`     | `unsigned int`      | 3D vector (unsigned int)   |
| `unitless::vec4u`     | `unsigned int`      | 4D vector (unsigned int)   |
| `unitless::vec2d`     | `double`            | 2D vector (double)         |
| `unitless::vec3d`     | `double`            | 3D vector (double)         |
| `unitless::vec4d`     | `double`            | 4D vector (double)         |

### Quantity Vectors

For physical data, you can use vectors of any quantity type. The generic form is:

- `vec2<T>`, `vec3<T>`, `vec4<T>` — N-dimensional vectors where `T` is any quantity type, such as `length`, `velocity`, `force`, etc.

For example:
- `vec3<length>` — 3D position vector (meters, feet, etc.)
- `vec2<velocity>` — 2D velocity vector (m/s, km/h, etc.)
- `vec4<force>` — 4D force vector

### Dimensional Analysis Example

One of the key advantages of GSEngine's vector system is automatic dimensional analysis at compile time. Below is an example of using vectors to compute the gravitational force between two objects, showcasing both arithmetic and dimension safety:

```cpp
using namespace gse;

// Gravitational Force: F = G * m1 * m2 / r^2 * (r_hat)
// - G: gravitational constant (N·m²/kg²)
// - m1, m2: masses
// - r: displacement vector
// - r_hat: unit vector in direction of r

mass m1 = kilograms(2.0f);
mass m2 = kilograms(5.0f);
vec3<length> r = { meters(3.0f), meters(4.0f), meters(0.0f) };

// Gravitational constant in SI units (N·m²/kg²)
constexpr auto G = newtons(6.67430e-11f) * meters(1.0f) * meters(1.0f) / (kilograms(1.0f) * kilograms(1.0f));

auto r_mag = magnitude(r);            // type: length
auto r_hat = normalize(r);            // type: unitless::vec3

auto F_mag = G * m1 * m2 / (r_mag * r_mag);   // type: force

vec3<force> F = F_mag * r_hat;        // type: vec3<force>

std::println("Gravitational force: {}", F);

// Compile-time errors will occur if you mix incompatible types, e.g.
// vec3<length> bad = r_hat + r; // Error: cannot add unitless and length vectors
```

### Construction & Access

```cpp
// Unitless vectors
unitless::vec2 velocity{1.0f, 2.0f};
unitless::vec3 direction{0.0f, 1.0f, 0.0f};

// Quantity vectors (T can be any quantity type)
vec3<velocity> v = { meters_per_second(5.0f), meters_per_second(0.0f), meters_per_second(2.0f) };

// Access components
auto x = v.x();      // meters_per_second(5.0f)
auto y = v[1];       // meters_per_second(0.0f)
```

### Arithmetic

All arithmetic preserves types and units:
- `+`, `-`, `*`, `/` with matching types or with scalars.
- Compound assignments (`+=`, `-=`, etc.).
- Operations between vectors with compatible element types.

Example:
```cpp
vec3<length> a{meters(1.0f), meters(2.0f), meters(3.0f)};
vec3<length> b{meters(4.0f), meters(5.0f), meters(6.0f)};
vec3<length> c = a + b; // (5, 7, 9) meters
vec3<length> d = c * 2.0f; // (10, 14, 18) meters
```

### Component Naming

For spatial, color, and generic use:
- `.x()`, `.y()`, `.z()`, `.w()` (spatial)
- `.r()`, `.g()`, `.b()`, `.a()` (color)

### Axes

The `axis` enum and `to_axis_v()` utility allow for easy construction of axis-aligned unit vectors:
```cpp
auto x_axis = unitless::axis_x; // (1, 0, 0)
auto y_axis = unitless::axis_y; // (0, 1, 0)
```

### Interoperability

- Vectors of quantities can be seamlessly converted to unitless vectors of their underlying values using `.as<Unit>()`.
- All arithmetic preserves units and type safety.

---

## Vector Math Functions

The vector math module provides a comprehensive set of mathematical operations for both unitless and quantity vectors. All functions are dimensionally aware, so they work seamlessly with physical units and prevent invalid operations at compile time.

### Core Operations

- **dot(lhs, rhs)**  
  Computes the dot product between two vectors. The result type is determined by the element types of the input vectors. For quantity vectors, the result carries the correct derived unit.

- **magnitude(v)**  
  Returns the Euclidean length of the vector. For quantity vectors, the return type is the underlying quantity type (e.g., `length` for a position vector).

- **normalize(v)**  
  Returns a unitless vector of the same dimension, representing the direction of `v`.

- **distance(a, b)**  
  Computes the Euclidean distance between two vectors. For quantity vectors, the result is of the base unit type (e.g., `length`).

- **cross(lhs, rhs) [3D only]**  
  Computes the cross product of two 3D vectors. Works with both unitless and quantity vectors.

- **project(a, b)**  
  Projects vector `a` onto vector `b`.

- **reflect(v, n)**  
  Reflects the vector `v` across the normal vector `n`.

- **angle_between(a, b)**  
  Computes the angle between two vectors in radians.

- **lerp(a, b, t)**  
  Linearly interpolates between vectors `a` and `b` by scalar `t`.

- **is_zero(v, [epsilon])**  
  Checks if all elements are (approximately) zero.

- **abs(v)**, **min(a, b)**, **max(a, b)**, **clamp(v, min_v, max_v)**  
  Per-component operations for unitless vectors.

- **hadamard_product(a, b)**  
  Element-wise product (Hadamard product) for unitless vectors.

- **approx_equal(a, b, epsilon)**  
  Checks if two unitless vectors are approximately equal, component-wise.

- **rotate(v, angle, i, j)**  
  Rotates a vector in the plane defined by axes `i` and `j` by the given angle (unitless vectors).

- **barycentric(p, a, b, c)**  
  Computes barycentric coordinates of point `p` with respect to triangle (`a`, `b`, `c`). Overloads exist for both unitless and quantity (e.g., `length`) vectors.

- **pow(v, exponent)**  
  Raises each component of the vector to the given power.

- **sin(v)**, **cos(v)**, **exp(v)**, **log(v)**  
  Per-component math functions for unitless vectors.

### Example Usage

```cpp
using namespace gse;

// Physical dot product (work = force • displacement)
vec3<force> force_vec{/* ... */};
vec3<length> displacement{/* ... */};
energy work = dot(force_vec, displacement); // Result: energy

// Normalizing a velocity vector
vec3<velocity> v = {/* ... */};
unitless::vec3 direction = normalize(v);

// Angle between two position vectors (returns radians)
vec3<length> a = {/* ... */};
vec3<length> b = {/* ... */};
float theta = angle_between(a, b);

// Reflecting a vector (e.g., physics collision response)
unitless::vec3 incident = {/* ... */};
unitless::vec3 normal = {/* ... */};
unitless::vec3 reflected = reflect(incident, normal);

// Barycentric coordinates for triangle in 3D space
unitless::vec3 bary = barycentric(p, a, b, c);

// Component-wise min/max/clamp for unitless vectors
unitless::vec3 clamped = clamp(incident, unitless::vec3{0.0f}, unitless::vec3{1.0f});
```

All functions are fully type-safe and perform dimensional analysis at compile time. Operations that would result in invalid units or mismatched dimensions produce clear compile errors.

---

## Matrices

GSEngine provides a flexible, type-safe matrix system for both unitless and quantity-based computations. Matrices are templated on element type, number of columns, number of rows, and (optionally) a physical dimension, enabling dimensionally-aware mathematical operations at compile time.

### Matrix Types and Aliases

Matrices are defined as `mat<T, Cols, Rows, Dim>`, where:
- `T` is the element type (`float`, `double`, `int`, etc.)
- `Cols` and `Rows` are the number of columns and rows
- `Dim` is an optional physical dimension (default is dimensionless)

Convenient aliases are provided:
| Alias        | Type                     | Description                   |
|--------------|--------------------------|-------------------------------|
| `mat2`       | `mat<float, 2, 2>`       | 2x2 float matrix              |
| `mat3`       | `mat<float, 3, 3>`       | 3x3 float matrix              |
| `mat4`       | `mat<float, 4, 4>`       | 4x4 float matrix              |
| `mat2i`      | `mat<int, 2, 2>`         | 2x2 int matrix                |
| `mat3i`      | `mat<int, 3, 3>`         | 3x3 int matrix                |
| `mat4i`      | `mat<int, 4, 4>`         | 4x4 int matrix                |
| `mat2d`      | `mat<double, 2, 2>`      | 2x2 double matrix             |
| `mat3d`      | `mat<double, 3, 3>`      | 3x3 double matrix             |
| `mat4d`      | `mat<double, 4, 4>`      | 4x4 double matrix             |

You can also use `mat<T, Cols, Rows, Dim>` and `matN_t<T, Dim>` for custom types and dimensions.

### Construction & Access

Matrices can be constructed using:
- Default (zero) constructor
- Diagonal value constructor (fills diagonal with value)
- From arrays or initializer lists of vectors
- From a quaternion (`mat3` or `mat4` only)

Example:
```cpp
using namespace gse;

// 3x3 identity matrix
mat3 I = identity<float, 3, 3>();

// 4x4 translation matrix
mat4 translation = identity<float, 4, 4>();
translation[3] = unitless::vec4{tx, ty, tz, 1.0f};

// Matrix from quaternion (rotation)
quat_t<float> q{1, 0, 0, 0};
mat3 rotation = mat3(q);

// Access columns and elements
float x = rotation[0][0];
```

### Matrix Operations

All operations are dimensionally aware and type-safe.

- **Addition/Subtraction:**  
  `mat3 a, b;  mat3 c = a + b;`

- **Multiplication:**  
  - Matrix × Matrix: `mat3 c = a * b;` (dimensions must match)
  - Matrix × Vector: `vec3 r = a * v;`
  - Matrix × Scalar: `mat3 d = a * 2.0f;`

- **Division:**  
  `mat3 e = a / 2.0f;`

- **Transpose:**  
  `mat3 t = a.transpose();`

- **Inverse (square matrices only):**  
  `mat3 inv = a.inverse();`

- **Determinant/Trace (square matrices only):**  
  `float d = a.determinant();`
  `float tr = a.trace();`

- **Negation:**  
  `mat3 neg = -a;`

### Matrix Math Utilities

The matrix math module provides utilities for common transformations and projections:

- **look_at(position, target, up):**  
  Constructs a 4x4 view matrix for camera transforms.

- **perspective(fov, aspect, near, far):**  
  Constructs a 4x4 perspective projection matrix.

- **orthographic(left, right, bottom, top, near, far):**  
  Constructs a 4x4 orthographic projection matrix.

- **translate(matrix, translation):**  
  Applies a translation to a 4x4 matrix.

- **rotate(matrix, axis, angle):**  
  Applies a rotation around an axis to a 4x4 matrix.

- **scale(matrix, scale):**  
  Applies scaling to a 4x4 matrix.

- **identity():**  
  Returns an identity matrix for any N×N size.

- **value_ptr(matrix):**  
  Returns a pointer to the underlying data for interoperability.

### Example: Transforming a Physics Vector

```cpp
using namespace gse;

// Transform a position in 3D space (with units)
mat4 transform = /* ... some combination of translate, rotate, scale ... */;
vec4<length> position = {meters(1.0f), meters(2.0f), meters(3.0f), meters(1.0f)};
vec4<length> new_position = transform * position;

// Compose two transformation matrices
mat4 combined = translate(transform, {meters(5.0f), meters(0.0f), meters(0.0f)});
```

All matrix operations preserve units and dimensions, producing compile-time errors for invalid operations (e.g., multiplying incompatible dimensions or non-square matrices for inversion).

---

## Quaternions

Quaternions in GSEngine provide a robust and efficient way to represent and manipulate 3D rotations. They avoid gimbal lock, allow smooth interpolation, and support a wide range of operations including rotation composition, inversion, and vector rotation.

### Quaternion Types and Aliases

Quaternions are provided as `quaternion<T>`, where `T` is the underlying scalar type (`float`, `double`, etc). Common aliases:
| Alias    | Type                    | Description                 |
|----------|-------------------------|-----------------------------|
| `quat`   | `quaternion<float>`     | 32-bit float quaternion     |
| `quatd`  | `quaternion<double>`    | 64-bit double quaternion    |
| `quati`  | `quaternion<int>`       | Integer quaternion          |
| `quat_t<T>` | `quaternion<T>`      | Generic                     |

### Construction & Access

Quaternions can be constructed in several ways:
- **Default** (identity rotation): `quaternion<float> q;`
- **From components:** `quaternion<float> q(s, x, y, z);`
- **From axis/angle:** `quaternion<float> q(axis, angle);`
- **From vector and scalar:** `quaternion<float> q(vec3, scalar);`
- **From 4D vector:** `quaternion<float> q(unitless::vec4{...});`

Component access:
- `.s()` — scalar (real) part
- `.x()`, `.y()`, `.z()` — imaginary (vector) part
- `.imaginary_part()` — returns a 3D vector of the imaginary part
- `.v4()` — returns all four components as a vector
- `operator[]` — indexed access

### Quaternion Math Operations

All quaternion operations are implemented as free functions and operators:

- **Addition/Subtraction:**  
  `q1 + q2`, `q1 - q2`

- **Multiplication/Division:**  
  - Quaternion × Quaternion: rotation composition (`q1 * q2`)
  - Quaternion × Scalar: scaling
  - Quaternion × Vector: rotates the vector by the quaternion

- **Compound Assignment:**  
  `q1 *= q2`, `q1 += q2`, etc.

- **Normalization:**  
  `normalize(q)`

- **Conjugate/Inverse:**  
  `conjugate(q)`, `inverse(q)`

- **Dot Product:**  
  `dot(q1, q2)`

- **Norm Squared:**  
  `norm_squared(q)`

- **Conversion:**  
  - `mat3_cast(q)`: quaternion to 3x3 rotation matrix
  - `from_mat4(m)`: matrix to quaternion
  - `to_euler_angles()`: quaternion to Euler angles

- **Identity Quaternion:**  
  `identity<type>()`

- **From Axis/Angle:**  
  `from_axis_angle(axis, angle)`

### Example Usage

```cpp
using namespace gse;

// Construct a quaternion representing a 90-degree rotation around Z
unitless::vec3 axis{0.0f, 0.0f, 1.0f};
angle angle = degrees(90.0f);
quat q = from_axis_angle(axis, angle);

// Rotate a vector by a quaternion
unitless::vec3 v{1.0f, 0.0f, 0.0f};
unitless::vec3 rotated = q * v;

// Compose two rotations
quat q2 = from_axis_angle(unitless::vec3{1.0f, 0.0f, 0.0f}, degrees(45.0f));
quat combined = q * q2;

// Convert to rotation matrix
mat3 rot_matrix = mat3_cast(q);

// Convert to Euler angles
vec3<angle> euler = q.to_euler_angles();
```

All quaternion operations are type-safe and optimized for performance, supporting seamless integration with GSEngine's vector and matrix types.

---

## Geometric Primitives

The GSEngine math module provides a collection of common 2D geometric primitives, all designed to work with both unitless and quantity-based vector types (e.g., `vec2`, `vec2<length>`, etc). All primitives are generic, type-safe, and integrate with the dimensional analysis system.

### Circle (`circle_t<T>`)

A 2D circle defined by a center and radius.
- `T` must be a 2D vector type (e.g., `unitless::vec2`, `vec2<length>`, etc).
- Enforces non-negative radius at compile time.

**Core API:**
- `circle_t(const circle_params&)` — construct from params `{center, radius}`
- `center()` — returns the center point.
- `radius()` — returns the radius.
- `contains(point)` — checks if a point is inside the circle.
- `intersects(other)` — checks if two circles overlap.

**Example:**
```cpp
circle_t<unitless::vec2> c({ .center = {0.0f, 0.0f}, .radius = 5.0f });
bool inside = c.contains({1.0f, 1.0f});
```

### Rectangle / AABB (`rect_t<T>`)

An axis-aligned rectangle (AABB) defined by two points (min and max).
- `T` must be a 2D vector type.
- Construction enforces min <= max.
- Provides a wide range of geometric queries and manipulation methods.

**Core API:**
- `rect_t(const min_max_params&)` — construct from `{min, max}`.
- `from_position_size(top_left, size)` — create from position and size.
- `bounding_box(a, b)` — smallest rectangle containing both inputs.
- `contains(point)` — checks if a point is inside.
- `intersects(other)` — intersection test.
- `inset(padding)` — shrink/grow rectangle by vector.
- `intersection(other)` — returns overlap as a rectangle, or empty if none.
- `left()`, `right()`, `top()`, `bottom()`, `width()`, `height()`, `center()`, etc.

**Example:**
```cpp
rect_t<vec2<length>> r({ .min = {meters(0), meters(0)}, .max = {meters(2), meters(2)} });
bool overlaps = r.intersects(rect_t<vec2<length>>{...});
auto c = r.center(); // returns vec2<length>
```

### Segment (`segment_t<T>`)

A 2D line segment between two points.
- `T` must be a 2D vector type.

**Core API:**
- `start`, `end` — endpoints
- `length()` — segment length (unit is `T::value_type`)
- `midpoint()` — returns the midpoint
- `angle()` — returns orientation as an `angle_t`

**Example:**
```cpp
segment_t<unitless::vec2> s{ {0,0}, {1,1} };
auto mid = s.midpoint();
auto len = s.length();
auto ang = s.angle();
```

### Primitive Intersection Utilities

The primitive math module also provides intersection utilities:

- `intersects(circle, rect)` — does the circle overlap the rectangle?
- `intersects(rect, circle)` — symmetric overload.

**Example:**
```cpp
circle_t<unitless::vec2> c({ .center = {0, 0}, .radius = 2 });
rect_t<unitless::vec2> r({ .min = {-1, -1}, .max = {1, 1} });
bool hit = intersects(c, r);
```

All primitives and queries are fully compatible with both unitless and quantity-based vectors, enabling type-safe geometry in both pixels and world units.

---