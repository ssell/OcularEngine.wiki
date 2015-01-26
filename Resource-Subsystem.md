## Overview

The resource subsystem manages the loading, unloading, and tracking of all file-based resources used by the engine. This includes any textures, models, shaders, or any other form of data that is stored on-disk.

## Detailed Design

### ResourceManager

The `ResourceManager` is the interface through which the user retrieves any valid resource. Although the user may explicitly request to load or unload a specific resource (for example in a loading screen when they know the resource is about to be used), this process is usually handled automatically by the manager.

The following public methods are available from the `ResourceManager`:

| Method | Brief|
|:---:|:---:|:---:|
| **GetResource** | Retrieves a reference to the resource. It is loaded if not in memory. |
| **IsLoaded** | If the resource is currently in-memory, returns true. |
| **ForceLoad** | Forces the resource to be loaded into memory. |
| **ForceUnload** | Forces the resource to be unloaded from memory, even if the reference count is > 0. |
| **GetMemoryUsage** | Returns the total amount of memory managed by the `ResourceManager`. |
| **GetMemoryUsageDetailed** | Returns a detailed listing of the amount of memory managed, broken up by resource type. | 
| **SetMemoryLimit** | Sets the upper-limit of the amount of memory to use before resources have to be unloaded. |
| **SetPriorityBehaviour** | Sets the method in which resources are evaluated to determine if they are the next to be unloaded. |