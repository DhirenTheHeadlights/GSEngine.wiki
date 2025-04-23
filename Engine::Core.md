# Introduction

The core module contains foundational infrastructure for the rest of GSEngine. This includes items such as the global clock, time management functionalities, ID generators and registries, JSON handling, scene management, and the global entity-component registry. 

### Global Clock & Time Management

GSEngine uses a global clock for physics calculations, graphics diagnostic & performance information, and for mutability control on specific components. However, the global clock is also available for end users as a convenient option for time management. Time-related functionalities are all contained within Clock.ixx, MainClock.ixx, Timer.ixx, and TimedLock.ixx. For guidance on using the main clock or custom clocks, please reference [Guide: Clocks & Time Management](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Guide:-Clocks-&-Time-Management).

### ID Generation

IDs are a way to make any object identifiable regardless of type. When an ID is generated, a reference to an "identifiable" object is stored by GSEngine. This allows any object to be retrieved by ID or by a string tag later on. It is important to note that this is a separate registry from the global entity-component registry, which stores all in-game "entities" and their relevant physical and rendering data. The regular ID registry simply allows retrieval and storage of objects for convenient access. For information on generating identifiable objects, storing IDs, and other related functionality, please reference [Guide: Identifiable Objects](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Guide:-Identifiable-Objects).

### JSON Handling
GSEngine provides its own lightweight JSON handler in order to reduce external dependencies and to improve ease of use for end users. See [Guide: JSON Parser](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Guide:-JSON-Parser) for more information.

### Scenes and Scene Handling
Scenes in GSEngine are a way of organizing objects depending on their relevance for rendering and update loops. They allow a developer to separate groups of entities based on relevance and to activate or deactivate them at any time. For instance, if a player is in Arbitrary-Zone-1, the engine can selectively render and process Zone 1 objects; Then Zone 2 can be activated as the player approaches, and eventually Zone 1 de-activated once they are far enough away. This provides a simple mechanism for reducing computational strain by reducing purposeless or redundant calculations while being simple to use. For guidance on creating and managing scenes, see [Guide: Scenes](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Guide:-Scenes).

### Entity-Component Registry
The Entity-Component Registry is a core feature of GSEngine's entity management. It maps all entities to their associated "components"; each component containing data required for physics calculations, rendering, movement updates, et cetera. The three major components are the Physics Component, Motion Component, and Render Component, but there are other minor variations for certain use cases. This allows targeted retrieval of relevant data for any and all entities in a GSEngine project. These components can be retrieved based on entity, or based on component type. For more information on using the registry or processing entity components, see [Guide: Entity-Component Registry](https://github.com/DhirenTheHeadlights/GSEngine/wiki/Guide:-Entity-Component-Registry).