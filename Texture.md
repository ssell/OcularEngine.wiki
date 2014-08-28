> Inherits from: [Object](Object)

### Overview

The **Texture** class is the parent of all textures in the Ocular Engine. There are multiple child texture classes available:

* [Texture1D](Texture1D)
* [Texture2D](Texture2D)
* [Texture3D](Texture3D)

### Usage

A Texture should always be created via the **[TextureManager](TextureManager)** so that it's memory can be managed and to ensure that duplicate copies of the same texture are not loaded into memory at the same time. New texture objects can either be loaded from a source asset file or created and instantiated at runtime.

### Needs

* Filter Mode
* Usage Mode (GPU only?)
* Apply 
