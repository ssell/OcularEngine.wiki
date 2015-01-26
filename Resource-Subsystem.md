## Overview

The resource subsystem manages the loading, unloading, and tracking of all file-based resources used by the engine. This includes any textures, models, shaders, or any other form of data that is stored on-disk.

## ResourceManager

The `ResourceManager` is the interface through which the user retrieves any valid resource. Although the user may explicitly request to load or unload a specific resource (for example in a loading screen when they know the resource is about to be used), this process is usually handled automatically by the manager.

The following public methods are available from the `ResourceManager`:

| Method | Example |
|:---:|:---:|:---:|
| **GetResource** | ... |
| **IsLoaded** | ... |
| **ForceLoad** | ... |
| **ForceUnload** | ... |
| **GetMemoryUsage** | ... |
| **GetMemoryUsageDetailed** | ... | 