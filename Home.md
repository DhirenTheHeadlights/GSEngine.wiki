# _**Introduction**_<img src="https://github.com/user-attachments/assets/bc9c5221-3242-4ec9-bc21-69ffaae8d7fb" width="100" height="100" align="center" />

GSEngine is a custom game engine built from the ground up with the goal of providing a simple, yet powerful, framework for game development. The engine is built with C++ 20 modules and is designed to be easily extendable and modifiable. The engine is currently in development, and is not yet feature complete. The engine was originally for a 3D shooter game, but the infrastructure is designed to be easily adapted to other types of games.

## _**Features**_
- Built with C++ 20 modules - requires a compiler and build system that supports this feature.
- Requires minimal external dependencies with plans of eliminating most in the future.
- Editor utilizing ImGui for debugging, runtime adjustments, and hot reloading of game code.
- Custom 3D math library, with support for robust matrix, quaternion, and vector operations. Vectors can optionally be templated for a specific unit-type (SI units are default)
- Physics engine with broad and narrow phase collision detection, supporting axis-aligned and oriented bounding boxes.
- Custom entity-component system with support for entity and component queuing using a universal registry.
- All entities are controlled by integrating hooks into the engine's registry separating functionality between user-defined modules.
- Rendering pipeline with multi-factor batch rendering, currently utilizing OpenGL & Vulkan, with support for custom shaders and lighting.
- Basic shaders and models are included in the project.
- Custom model loading from both .obj files with optional .mtl or texture sampler pair, with automatic model reuse to minimize load times.
- Scene based engine with support for multiple scenes, completely extendable through inheritance.
- Function-callback input system to allow easy keymapping and minimize redundant polling/input data.
- Dedicated server tool using WinSock with upcoming support for universal network-sync variable flags; currently supports network sync for user input and entity-component data.

### _**Main Components**_

GSEngine is constructed with six main components:
- [Platform](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Platform): Handles back-end Vulkan and GLFW implementation, platform-specific requirements, as well as input handling and debug utilities.
- [Core](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Core): Fundamental features such as a global clock, entity registries, scene management, JSON utility, and more.
- [Physics](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Physics): Implements a custom grounds-up low profile mathematics library, physics calculations, entity physics and motion components, and more.
- [Graphics](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Graphics): Performs render loop, shader creation & management, entity render-relevant data, Vulkan & OpenGL integration, and more.
- [Audio](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Audio): Performs audio processing and playback management.
- [Network](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Network): Winsock implementation and automatic data serialization/deserialization for network sync as well as socket binding and other minor networking utilities.

### _**Secondary Components**_

The following components are not part of the engine itself, but use the aforementioned engine components to provide the end product:

- [Game](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Game): The actual game logic, largely utilizing GSEngine's provided scenes, models, textures, and entity-component systems while the engine does the heavy lifting.
- [Server](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Server): This runs a non-rendering version of the regular game loop in conjunction with a server update loop, which then synchronizes using the Network component's built-in reception & update process. Currently runs a command-line dedicated server interface.