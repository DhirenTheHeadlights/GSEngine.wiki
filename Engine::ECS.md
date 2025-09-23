# GSEngine Entity Component System (ECS)

GSEngine implements a modern, flexible Entity-Component-System architecture that provides a powerful foundation for game development. This document explains the core concepts, usage patterns, and best practices for using the ECS system.

---

## Core Architecture

GSEngine's ECS implementation consists of several core elements:

### Entity

An entity is a lightweight identifier that represents a game object. Unlike traditional ECS implementations where entities are just IDs, GSEngine's entities also maintain:

- A unique ID (via the ID system)
- An index for fast lookup
- A generation counter for safe reuse

### Components

Components are pure data containers that describe aspects of an entity. They follow these principles:

- Single-responsibility principle - one component for one aspect
- Stateless beyond their data
- No behavior or logic
- Attached to a single entity via `owner_id`

### Hooks

Hooks are behavior classes that implement entity logic. They:

- Attach to entities and can access their components
- Implement lifecycle methods (initialize, update, render, shutdown)
- Can add/remove components and other hooks
- Can be composed to build complex behaviors

### Registry

The registry manages entities, components, and hooks. It provides:

- Entity creation and lifecycle management
- Component and hook storage and lookup
- Type-safe access to components and hooks
- Deferred actions for safe modifications during iteration

### Scene

A scene is a higher-level container that:

- Manages a collection of entities
- Has its own lifecycle (initialize, update, render, shutdown)
- Contains a registry of entities, components, and hooks
- Can be activated/deactivated for scene transitions

---

## Entity & Component Lifecycle

### Entity Creation

Entities in GSEngine follow a two-phase creation process:

1. **Creation Phase**: Entities are created but remain inactive
   ```cpp
   // Create an entity with a name (returns an ID)
   id entity_id = registry.create("player");
   ```

2. **Activation Phase**: When activated, all components are initialized
   ```cpp
   // Activate the entity and all its components
   registry.activate(entity_id);
   ```

This two-phase approach allows for setting up complex entity relationships before activating them.

### Component Management

Components are managed through type-based linking:

```cpp
// Add a component to an entity
registry.add_component<physics_component>(entity_id, {.mass = 10.0f});

// Access a component (throws if not found)
auto& physics = registry.linked_object<physics_component>(entity_id);

// Try to access a component (returns nullptr if not found)
if (auto* physics = registry.try_linked_object<physics_component>(entity_id)) {
    physics->mass = 20.0f;
}

// Remove a component
registry.remove_link<physics_component>(entity_id);
```

Components are fully type-safe and can be accessed by the entity's ID or by a link ID unique to the component instance.

---

## Hooks: Behavior Implementation

Hooks are the primary way to implement entity behavior in GSEngine. There are two main types:

### Entity Hooks

Entity hooks attach to entities and implement their behavior:

```cpp
class player_hook final : public gse::hook<gse::entity> {
public:
    // Optional constructor parameters via the params struct
    struct params {
        float speed = 5.0f;
    };
    
    using hook::hook; // Pulls in base constructor that correctly takes in the scene, registry, and input params struct described just above
    
    // Lifecycle methods
    auto initialize() -> void override {
        // Add components to this entity
        add_component<physics::motion_component>({
            .mass = kilograms(80.0f)
        });
        
        // Add another hook
        add_hook<weapon_hook>();
    }
    
    auto update() -> void override {
        // Access components
        auto& motion = component<physics::motion_component>();
        
        // Implement behavior
        if (keyboard::held(key::w)) {
            apply_force(motion, vec3<force>(0, 0, m_move_force));
        }
    }
    
private:
    float m_speed;
    force m_move_force = newtons(1000.0f);
};
```

Entity hooks can also interact with components added by other hooks using deferred actions:

```cpp
// Configure a component when it becomes available
configure_when_present<render_component>([](auto& render) {
    render.visible = false;
});

// Or with auto type deduction from lambda parameter
configure_when_present([](render_component& render) {
    render.visible = false;
});
```

### Scene Hooks

Scene hooks attach to scenes and implement scene-level behavior:

```cpp
class level_hook final : public gse::hook<gse::scene> {
public:
    using hook::hook;
    
    auto initialize() -> void override {
        // Create entities with a fluent builder API
        build("Player")
            .with<player_hook>({.speed = 10.0f})
            .with<physics::collision_component>();
            
        build("Enemy")
            .with<enemy_hook>()
            .with<physics::motion_component>({
                .current_position = vec3<length>(0, 0, 10)
            });
    }
    
    auto update() -> void override {
        // Scene-level logic
        if (player_defeated) {
            // Game over logic
        }
    }
};
```

---

## Components & Hooks: Types and Parameters

### Component Structure

Components inherit from `component<Data>`, which combines ownership and data:

```cpp
struct physics_data {
    vec3<length> position;
    vec3<velocity> velocity;
    mass mass = kilograms(1.0f);
};

// Result: component<physics_data>
// - Has owner_id from identifiable_owned_only_uuid
// - Contains physics_data fields
```

### Parameter Structs

Both components and hooks can use a `params` struct for construction:

```cpp
class sphere final : public hook<entity> {
public:
    struct params {
        vec3<length> initial_position;
        length radius = meters(1.0f);
        int sectors = 16;
        int stacks = 8;
    };
    
    using hook::hook; // Pulls in base class constructor that correctly takes in a `params` struct
    
    auto initialize() -> void override {
        // Use parameters to configure the entity
        add_component<physics::motion_component>({
            .current_position = m_params.initial_position,
            .mass = calculate_mass(m_params.radius)
        });
    }
    
private:
    params m_params;
};
```

---

## Scene Management

Scenes provide a way to organize entities and manage game state:

```cpp
// Create a scene
auto game_scene = std::make_unique<gse::scene>("GameScene");

// Add hooks to the scene
game_scene->add_hook(std::make_unique<level_hook>(game_scene.get()));

// Add to the scene manager
gse::scene_loader::add(std::move(game_scene));

// Switch scenes based on a condition
gse::scene_loader::queue(gse::find("GameScene"), []{ 
    return keyboard::pressed(key::enter); 
});
```

Every scene automatically includes a `default_scene` hook that handles:
- Activating queued entities when the scene activates
- Updating and rendering all entity hooks
- Cleaning up entities when the scene is deactivated

---

## Example: Complete Game Object

Here's a complete example of a game object with physics, rendering, and custom behavior:

```cpp
class bouncing_ball final : public gse::hook<gse::entity> {
public:
    struct params {
        vec3<length> initial_position;
        length radius = meters(0.5f);
        color ball_color = colors::red;
    };
    
    bouncing_ball(const params& p) : m_params(p) {}
    
    auto initialize() -> void override {
        // Add physics components
        add_component<physics::motion_component>({
            .current_position = m_params.initial_position,
            .mass = kilograms(2.0f),
            .affected_by_gravity = true
        });
        
        // Add collision
        add_component<physics::collision_component>({
            .shape = physics::sphere_shape(m_params.radius)
        });
        
        // Add rendering
        auto material = gse::material::create_basic(m_params.ball_color);
        add_component<render_component>({
            .models = { procedural_model::sphere(material, m_params.radius) }
        });
        
        // Add bounce behavior
        add_hook<bounce_hook>({.bounce_factor = 0.8f});
    }
    
    auto update() -> void override {
        // Handle ball-specific updates
        if (keyboard::pressed(key::space)) {
            // Apply an upward force when space is pressed
            auto& motion = component<physics::motion_component>();
            apply_impulse(motion, vec3<force>(0, newtons(1000), 0), seconds(0.1f));
        }
    }
    
private:
    params m_params;
};
```

And how it would be used in a scene:

```cpp
class game_scene final : public gse::hook<gse::scene> {
public:
    using hook::hook;
    
    auto initialize() -> void override {
        // Create the floor
        build("Floor")
            .with<gse::box>({
                .initial_position = vec3<length>(0, -1, 0),
                .size = vec3<length>(20, 1, 20)
            });
            
        // Create a bouncing ball
        build("Ball")
            .with<bouncing_ball>({
                .initial_position = vec3<length>(0, 5, 0),
                .radius = meters(0.5f),
                .ball_color = colors::blue
            });
            
        // Create player
        build("Player")
            .with<player_hook>();
            
        // Create multiple enemies
        for (int i = 0; i < 5; i++) {
            build(std::format("Enemy_{}", i))
                .with<enemy_hook>({
                    .initial_position = vec3<length>(i * 2.0f, 0, 10)
                });
        }
    }
};
```

---

## Best Practices

### Entity Composition

- Use hooks for behavior and components for data
- Compose complex entities from multiple small, focused hooks
- Use the builder pattern for clear entity setup

### Component Design

- Keep components small and focused
- Use physics quantities with units for type safety
- Use `params` structs for optional parameters with defaults

### Hook Design

- Single responsibility principle - one hook, one behavior
- Use `configure_when_present` for cross-hook dependencies
- Implement all lifecycle methods appropriately

### Deferred Actions

- Use deferred actions for changes during iteration
- Use `configure_when_present` for components added by other hooks
- Clean up pending actions in `shutdown()`