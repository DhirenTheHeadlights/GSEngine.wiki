_**Introduction**_

GSEngine is a custom game engine built from the ground up with the goal of providing a simple, yet powerful, framework for game development. The engine is built with C++ 20 modules and is designed to be easily extendable and modifiable. The engine is currently in development, and is not yet feature complete. The engine was originally for a 3D shooter game, but the infrastructure is designed to be easily adapted to other types of games.

_**Features**_
- Built with C++ 20 modules - requires a compiler and build system that supports this feature.
- Requires minimal external dependencies with plans of eliminating most in the future.
- Custom 3D math library, with support for robust matrix, quaternion, and vector operations. Vectors can optionally be templated for a specific unit-type (SI units are default)
- Physics engine with broad and narrow phase collision detection, supporting axis-aligned and oriented bounding boxes.
- Custom entity-component system with support for entity and component queuing using a universal registry.
- All entities are controlled by integrating hooks into the engine's registry separating functionality between user-defined modules.
- Rendering pipeline with multi-factor batch rendering, currently utilizing OpenGL & Vulkan, with support for custom shaders and lighting.
- Basic shaders and models are included in the project.
- Custom model loading from both .obj files with optional .mtl or texture sampler pair, with automatic model reuse to minimize load times.
- Scene based engine with support for multiple scenes, completely extendable through inheritance.
- Editor utilizing ImGui for debugging, runtime adjustments, and hot reloading of game code.
- Dedicated server tool using WinSock with upcoming support for universal network-sync variable flags; currently supports network sync for user input and entity-component data.
- Function-callback input system to allow easy keymapping and minimize redundant polling/input data.
