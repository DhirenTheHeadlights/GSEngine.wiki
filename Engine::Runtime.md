# Runtime

The runtime module is the primary interface for managing scenes, engine lifecycle, and core systems in GSEngine. It is designed to orchestrate initialization, updates, rendering, and shutdown for the engine and all active scenes. The engine exposes hooks for custom logic, and integrates with subsystems like graphics, physics, input, and networking. The typical usage pattern is to implement custom hooks for engine or scene behavior, then start the engine with those hooks. The runtime will handle the main loop, including event polling, scene updates, rendering, and shutdown logic.

---

## Example Usage

Below is a generic example of how to use the runtime interface to set up a simple application with custom engine and scene hooks.

```cpp
import gse;

// Custom engine hook: add behavior to the engine lifecycle
class my_engine_hook : public gse::hook<gse::engine> {
public:
    using hook::hook;

    void initialize() override {
        // Custom initialization logic
    }

    void update() override {
        // Custom per-frame logic
    }

    void render() override {
        // Custom rendering logic
    }
};

// Custom scene hook: extend scene functionality
class my_scene_hook : public gse::hook<gse::scene> {
public:
    using hook::hook;

    void initialize() override {
        // Scene setup
    }

    void update() override {
        // Scene update logic
    }

    void render() override {
        // Scene rendering
    }
};

// Entry point
int main() {
    // Create a scene and attach a custom hook
    auto scene = std::make_unique<gse::scene>("MainScene");
    scene->add_hook(std::make_unique<my_scene_hook>(scene.get()));

    // Register the scene with the scene loader
    gse::scene_loader::add(scene);

    // Optionally, queue scene activation (e.g., on a key press)
    gse::scene_loader::queue(gse::find("MainScene"), [] {
        return /* condition to activate scene */;
    });

    // Start the engine with your custom engine hook
    gse::start<my_engine_hook>();

    return 0;
}
```

### How It Works

- **Hooks:** Create classes inheriting from `gse::hook<gse::engine>` or `gse::hook<gse::scene>` to customize behavior.
- **Scene Registration:** Use `gse::scene_loader::add` to add scenes; attach hooks for scene-specific logic.
- **Activation Queue:** Use `gse::scene_loader::queue` to activate scenes based on triggers (e.g., keyboard input).
- **Startup:** Call `gse::start` with your hook(s) to launch the engine and main loop.

This structure allows you to build complex applications by composing engine and scene behaviors, while the runtime handles initialization, updating, rendering, and shutdown.

---