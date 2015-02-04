## Overview

The resource subsystem manages the loading, unloading, and tracking of all file-based resources used by the engine. This includes any textures, models, shaders, or any other form of data that is stored on-disk.

General use of the resource system revolves around a single class, `ResourceManager`, and just one of it's public methods: `GetResource`. Though many more methods are available for more advanced usage, typical system use will not employ them.

When requesting a resource, you simply provide the local path and filename of the resource from the root `Resources/` directory (or directories), minus the extension. For example, if you have a resource structure as follows:

    OcularProject/
        Binaries/
        Intermediate/
        Resources/
            Models/
            Textures/
                Buildings/
                Terrain/
                    GrassDead.png
                    GrassGreen.tga
        Source/

You would retrieve the `GrassGreen.tga` texture as follows:

    ResourceManager->getResource("Textures/Terrain/GrassGreen");

**Note:** 

The relative path provided to `getResource` is operating system independent. On Windows you may use `/` and on Linux-based systems `\\`. The manager converts them internally to what the native system uses. Feel free to mix and match (e.g `/path\\to/resource`), but just don't get too crazy and start using `\/` or `/\`!

## Design

### File System

A key part of the resource subsystem is knowing where to look for the resource files. By default, it looks for any folder named `Resources/`, at or below the running directory level. The folder to search for may be changed by calling `ResourceManager::SetRootDirectory`.

When a `Resources/` directory is discovered, it content's are searched recursively and all discovered files are tracked by the `ResourceManager` at the time of it's initialization. The manager can be forced to re-check the resource folders for new or removed files by calling `ResourceManager::ForceSourceRefresh` which is useful if you know, or expect, that files have been modified.

Multiple `Resources/` folders may be used, but care should be taken to ensure that there are no naming conflicts to avoid the wrong resource file from being used. In the event of a naming conflict, a warning will be generated during resource filesystem exploration (or refresh) and the first-discovered file will be the one tracked.

For example in the case of:

    Resources/
        Textures/
            Grass.png
    Models/
        Resources/
            Textures/
                Grass.png

then the `Resources/Textures/Grass.png` will be used instead of `Models/Resources/Textures/Grass.png`.

### Resource Class

...

### ResourceExplorer Class

Responsible for discovering all resource files.

...

### ResourceManager Class

The `ResourceManager` is the interface through which the user retrieves any valid resource. Although the user may explicitly request to load or unload a specific resource (for example in a loading screen when they know the resource is about to be used), this process is usually handled automatically by the manager.

The following public methods are available from the `ResourceManager`:

| Method | Brief|
|:---:|:---:|:---:|
| **ForceSourceRefresh** | Forces a refresh of all source folder contents. |
| **ForceLoad** | Forces the resource to be loaded into memory. |
| **ForceUnload** | Forces the resource to be unloaded from memory, even if the reference count is > 0. |
| **GetMemoryUsage** | Returns the total amount of memory managed by the `ResourceManager`. |
| **GetMemoryUsageDetailed** | Returns a detailed listing of the amount of memory managed, broken up by resource type. | 
| **GetResource** | Retrieves a reference to the resource. It is loaded if not in memory. |
| **IsLoaded** | If the resource is currently in-memory, returns true. |
| **LoadUnmanaged** | Loads a resource file outside of the resource directories that will not be managed. |
| **SetMemoryLimit** | Sets the upper-limit of the amount of memory to use before resources have to be unloaded. |
| **SetPriorityBehaviour** | Sets the method in which resources are evaluated to determine if they are the next to be unloaded. |
| **SetSourceBlacklist** | Adds or removes file patterns to the ResourceManager's blacklist. |
| **SetSourceDirectory** | Sets the name of the source director(ies) to check for resource files in. |

Internally, resources are stored in an STL `unordered_map` for [fast access](http://supercomputingblog.com/windows/ordered-map-vs-unordered-map-a-performance-study/). The key is the local path from the root directory, excluding file extension.

### Unmanaged Resources

While most, if not all, resources will reside in the designated resource directories, there may be times that the user will want to either do a one-off instance of resource creation or load a resource from an untracked directory.

To facilitate this need, the `ResourceManager` can explicitly create a new resource via `::loadUnamanaged`. The resource created by this is not tracked by the manager and it is up to the caller to properly release it.