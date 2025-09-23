# ID System

The ID system in GSEngine is a fundamental building block that provides globally unique, reliable, and performant identification for all game objects, resources, and components. It combines the speed of numeric IDs with the readability of string tags, while providing mechanisms for ownership relationships and efficient collections.

---

## Core Concepts

### ID

The `id` class is the central type in the system, containing:
- A numeric identifier (`uuid` - 64-bit unsigned integer)
- A human-readable string tag
- Thread-safe global registration

Every valid ID is globally unique across the entire application and registered in a central repository, making it safe to use for referencing and cross-component communication.

### ID Registry

Behind the scenes, all IDs are managed by a global thread-safe registry that:
- Guarantees uniqueness of ID numbers
- Maps between string tags and numeric IDs
- Provides efficient lookups in both directions
- Ensures thread safety through a shared mutex

The registry maintains two collections:
- IDs by UUID for fast numeric lookups
- A map from tags to UUIDs for fast string lookups

---

## Creating and Finding IDs

### Generating IDs

The system provides several ways to create IDs:

```cpp
// Create an ID with an automatic number and specified tag
id player_id = generate_id("player");

// Create an ID with a specific number (must be unique)
id custom_id = generate_id(42);

// Create a temporary ID (not registered in the global registry)
id temp_id = generate_temp_id(1000, "temporary");
```

### Finding Existing IDs

To retrieve existing IDs:

```cpp
// Find by numeric ID
id found_id = find(42);

// Find by string tag
id player = find("player");

// Check existence
bool exists_by_number = exists(42);
bool exists_by_tag = exists("player");
```

### ID Properties

An `id` object provides:

```cpp
id obj_id = generate_id("object");

uuid num = obj_id.number();  // Get numeric ID
std::string tag = obj_id.tag();  // Get string tag
bool valid = obj_id.exists();  // Check if valid (registered)

// IDs with the same number compare equal
bool same = (obj_id == other_id);

// IDs automatically format as [number: tag]
std::println("Object: {}", obj_id);
```

---

## ID-Based Classes

### `identifiable`

Base class for objects with an intrinsic identity:

```cpp
class my_object : public identifiable {
public:
    my_object(const std::string& name) : identifiable(name) {}
};

my_object player("hero");
id player_id = player.id();  // Access the object's ID
```

You can also create an identifiable from a filesystem path, which will use the filename (without extension) as the tag:

```cpp
identifiable resource("/assets/textures/grass.png");  // ID tag will be "grass"
```

### `identifiable_owned`

Base class for objects that belong to another identifiable object:

```cpp
class weapon : public identifiable_owned {
public:
    weapon(const id& owner) : identifiable_owned(owner) {}
};

my_object player("hero");
weapon sword(player.id());  // Sword belongs to player

id owner = sword.owner_id();  // Get owner's ID
sword.swap(other_player.id());  // Change ownership
```

### `identifiable_owned_only_uuid`

A more lightweight version of `identifiable_owned` that only stores the numeric part of the owner's ID:

```cpp
class light_component : public identifiable_owned_only_uuid {
public:
    light_component(const id& owner) : identifiable_owned_only_uuid(owner) {}
};

// Uses less memory but requires a lookup to get the full owner ID
id owner = light_component.owner_id();  // Performs a registry lookup
```

---

## ID-Mapped Collections

The `id_mapped_collection<T, PrimaryIdType>` provides an efficient way to store and retrieve objects by ID:

```cpp
// Create a collection of player objects mapped by ID
id_mapped_collection<player_data> players;

// Add an object with its ID
id player_id = generate_id("player1");
players.add(player_id, player_data{...});

// Lookup by ID (returns pointer or nullptr)
if (player_data* p = players.try_get(player_id)) {
    p->health -= 10;
}

// Remove by ID
players.remove(player_id);

// Extract an object (removes and returns it)
std::optional<player_data> extracted = players.pop(player_id);

// Check existence
bool has_player = players.contains(player_id);

// Get all items as a span
std::span<player_data> all_players = players.items();
```

Key features:
- O(1) lookups, insertions, and removals
- SOA (structure of arrays) layout for better cache locality
- Compact storage with efficient swap-remove implementation
- Safe pointer stability during iteration

---

## Thread Safety

The ID registry uses a `std::shared_mutex` to provide:
- Multiple simultaneous readers (for lookups)
- Exclusive writer access (for ID generation)

This makes it safe to use the ID system from multiple threads, with lookups being particularly efficient.

---

## Concepts and Type Traits

The ID system provides the `is_identifiable<T>` concept to detect types that can provide an ID:

```cpp
template <typename T>
concept is_identifiable = std::derived_from<T, identifiable> || std::same_as<T, entity>;
```

This is used throughout the engine for type constraints and specializations.

---

## Best Practices

### When to Use Each Class

- **`id`**: When you need a pure identifier without behavior
- **`identifiable`**: For objects with intrinsic identity (entities, resources)
- **`identifiable_owned`**: For objects that belong to another object and need the full owner ID
- **`identifiable_owned_only_uuid`**: For components and lightweight objects where you only need numeric ownership

### ID Naming

- Use descriptive tags that make debugging easier
- Consider adding type information to tags for components
- For dynamic objects, include instance information (e.g., "enemy_42")

### ID Storage

- Store IDs by value, not by reference (they are small and efficient)
- For maximum performance in hot paths, consider storing just the `uuid` and looking up the full `id` when needed

---

## Implementation Details

The ID system's thread-safe registry is implemented using a singleton pattern with static storage:

```cpp
auto id_registry() -> std::pair<std::shared_mutex&, id_registry_data&> {
    static std::shared_mutex m;
    static id_registry_data instance;
    return { m, instance };
}
```

The ID lookup uses transparent comparators to avoid string allocations during lookups:

```cpp
struct transparent_hash {
    using is_transparent = void;
    auto operator()(std::string_view sv) const noexcept { 
        return std::hash<std::string_view>{}(sv); 
    }
};
```

---

## Example: Complete Entity Management

This example shows how to use the ID system for complete entity management:

```cpp
// Create entity manager
class entity_manager {
private:
    id_mapped_collection<entity_data> m_entities;
    
public:
    // Create a new entity
    id create_entity(const std::string& name) {
        id entity_id = generate_id(name);
        m_entities.add(entity_id, entity_data{});
        return entity_id;
    }
    
    // Add a component to an entity
    template <typename T>
    T* add_component(const id& entity_id, T component) {
        if (auto* entity = m_entities.try_get(entity_id)) {
            return entity->components.add(component.type_id(), std::move(component));
        }
        return nullptr;
    }
    
    // Get a component from an entity
    template <typename T>
    T* get_component(const id& entity_id) {
        if (auto* entity = m_entities.try_get(entity_id)) {
            return entity->components.try_get(T::static_type_id());
        }
        return nullptr;
    }
};

// Usage
entity_manager entities;
id player = entities.create_entity("player");
id enemy = entities.create_entity("enemy");

entities.add_component(player, health_component(100));
entities.add_component(enemy, health_component(50));

// Later retrieval
health_component* player_health = entities.get_component<health_component>(player);
```