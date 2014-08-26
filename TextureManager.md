### Overview 

The **TextureManager** class is the interface through which all [Texture](Texture) objects should be created and retrieved. It employs a [TextureCache](TextureCache) to handle texture loading/unloading.

At initialization the manager populates a map of all valid texture files inside the assets directory. This map will have to be explicitly repopulated if new files are added to the assets folder during runtime execution.

### Usage

During typical usage of the Ocular Engine, the **TextureManager** class should never be directly instantiated.  

Textures are retrieved by supplying a string name. If the texture is already loaded in memory, then a reference is provided. Else, if a valid texture file with a matching name exists in the assets folder, then that file is loaded into memory.