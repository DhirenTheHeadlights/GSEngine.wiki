# Introduction

The Platform provides basic connection to OS and hardware for the rest of the Engine to use. This includes Vulkan and OpenGL base implementations, input management, error handling & exceptions, and any future additions in the category. 


### OpenGL and Vulkan Integration

The Platform handles initialization and context management for Vulkan and OpenGL rendering; creation of framebuffers or swap chain objects and their configurations, et cetera. This provides the basis on which the entire render loop operates in the Graphics component. These implementations are largely contained within Context.ixx and Window.ixx.

### Input Handling

GSEngine's input handling system relies on a key-function callback system. This allows a consistent library of key-mappings, so the input handler knows at any given time which inputs are actually relevant. The input handler contains basic hardware integration infrastructure such as key-button maps, as well as managing this callback system. For more detail on the callback and input polling loop and its benefits, refer to [Input Handling](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Input-Handling).

### Exception Handling

To provide more detailed debugging information and exception handling than the built-in C++ functionality, GSEngine provides an assertion system which breaks runtime when triggered. Assert.ixx includes functions for different types of assertions which allow for runtime retries to improve debugging; taking in any variety of conditional statements and a custom error message as desired. See [Exception Handling](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Engine::Input-Handling) for more information.

