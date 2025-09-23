# Utility

The utility module provides a rich set of foundational helpers for managing time, object identity, components, collections, and other core patterns. These utilities are designed for robust and type-safe use throughout the engine and user code.

---

## Clocks and Timing

- **`clock`**  
  A simple timer for measuring elapsed durations.
  - `elapsed()` — returns time since construction/reset as a `time` quantity.
  - `reset()` — resets timer, returns elapsed time.

**Example:**
```cpp
using namespace gse;
clock timer;
do_work();
auto elapsed = timer.elapsed(); // returns a time quantity
```

---

- **`system_clock`**  
  Global engine clock system for frame timing.
  - `update()` — updates delta time and frame rate.
  - `dt()` — returns delta time for the current frame.
  - `now()` — returns total engine runtime.
  - `fps()` — returns the current frame rate.

**Example:**
```cpp
gse::system_clock::update();
auto frame_time = gse::system_clock::dt();
auto current_fps = gse::system_clock::fps();
```

---

- **`interval_timer`**  
  Tracks intervals for periodic updates (e.g., cooldowns, periodic events).
  - `tick(dt)` — returns true if interval elapsed.
  - `reset()` — resets the interval.

**Example:**
```cpp
interval_timer cooldown_timer(seconds(1.0f));
if (cooldown_timer.tick(gse::system_clock::dt())) {
    // Do something every 1 second
}
```

---

- **`scoped_timer`**  
  RAII timer for profiling code blocks. Prints elapsed time on destruction if enabled.

**Example:**
```cpp
{
    scoped_timer timer("expensive_operation", true);
    expensive_operation();
} // Prints: Timer 'expensive_operation' completed in ...ms
```

- **`add_timer(name, func)`**  
  Utility to time the execution of a function and log it under a named timer.

---

## Identity and Ownership

GSEngine provides a robust ID and identity system for objects and resources.  
**See the [ID System documentation](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::ID) for full details.**

---

- **`identifiable`**  
  Base class for objects with an `id`.  
  - Can be constructed from a tag or a filesystem path.

**Example:**
```cpp
struct entity : identifiable {
    entity(const std::string& name) : identifiable(name) {}
};
entity e("enemy");
auto eid = e.id();
```

- **`identifiable_owned`**  
  For objects with an owner ID, supports swapping ownership.

**Example:**
```cpp
struct entity : identifiable {
    entity(const std::string& name) : identifiable(name) {}
};
entity parent("parent");
entity child("child");

// Give child an owner (the parent's id)
identifiable_owned o(parent.id());

// Reassign ownership to a new parent (another identifiable)
entity new_parent("new_parent");
o.swap(new_parent);
```

- **`identifiable_owned_only_uuid`**  
  Like above, but uses only the UUID for ownership (smaller footprint).

**Example:**
```cpp
identifiable_owned_only_uuid weak_ref(parent.id());
```

---

## Components

Components in GSEngine are the data holders for the ECS (Entity-Component-System) model.  
See the [Component & ECS documentation](./ECS.md) for a deep dive into how components work.

- **`component<Data>`**  
  Base for ECS-style components, associates data with an owner (entity).

**Example:**
```cpp
struct health_data { int hp; };
component<health_data> health(entity_id, {100});
```

- **`id_mapped_collection<T, IdType>`**  
  Efficient map from IDs to objects. Supports:
  - `add(id, obj)`, `remove(id)`, `pop(id)`
  - `try_get(id)` (pointer access)
  - `items()` (span of all items)
  - `contains(id)`, `size()`, `clear()`

**Example:**
```cpp
id_mapped_collection<component<health_data>> health_components;
health_components.add(entity_id, health);
if (auto* p = health_components.try_get(entity_id)) {
    p->hp -= 10;
}
```

---

## ECS

GSEngine features a flexible and modular ECS (Entity-Component-System) framework, supporting:
- Dynamic entity creation and activation
- Type-safe component linking and lookup
- Hooks for per-entity and per-scene logic
- Scene management and deferred activation

**See the [ECS documentation](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::ECS) for details and usage patterns.**

**Example:**
```cpp
scene my_scene("GameScene");

// Add an entity
auto player_id = my_scene.add_entity("Player");

// Add a component to an entity
struct health_data { int hp; };
my_scene.registry().add_component<component<health_data>>(player_id, {100});
```

---

## Timer Locks

- **`timed_lock<T>`**  
  Value which can only be mutated after a cooldown period.
  - Assignment resets the timer if enough time has passed.
  - `try_get_mutable_value()` — get mutable access if cooldown elapsed.
  - `value()` — always returns the current value.

**Example:**
```cpp
timed_lock<int> cooldown(0, seconds(1));
cooldown = 42; // Only updates if cooldown expired
```

- **`quota_timed_lock<T, N>`**  
  Like `timed_lock`, but allows a limited quota of mutations during the cooldown.

**Example:**
```cpp
quota_timed_lock<int, 3> quota_lock(0, seconds(1));
quota_lock = 5; // Up to 3 times before cooldown
```

---

## Miscellaneous Utilities

- **`de_ref(val)`**  
  Dereference a pointer, smart pointer, or just forward the value.

**Example:**
```cpp
std::unique_ptr<int> p = std::make_unique<int>(4);
int& r = de_ref(p); // r == 4
```

- **`bulk_invoke(container, member_func, ...)`**  
  Invoke a member function on each element in a container (pointer-safe).

**Example:**
```cpp
std::vector<std::unique_ptr<component<health_data>>> comps;
bulk_invoke(comps, &component<health_data>::reset);
```

- **`variant`/`match`**  
  Pattern matching for `std::variant`—enables chained `if_is<T>(...)`, `else_if_is<T>(...)`, and `otherwise(...)` for clean visitation.

**Example:**
```cpp
std::variant<int, float, std::string> v = 42;
match(v)
    .if_is<int>([](int i) { /* ... */ })
    .else_if_is<float>([](float f) { /* ... */ })
    .otherwise([](auto&& val) { /* ... */ });
```