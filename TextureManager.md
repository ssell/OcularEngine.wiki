### Overview 

The **TextureManager** class is the interface through which all [Texture](Texture) objects should be created and retrieved. It employs a [TextureCache](TextureCache) to handle texture loading/unloading.

### Usage

During typical usage of the Ocular Engine, the **TextureManager** class should never be directly instantiated.  

Textures are retrieved by supplying a string name. If the texture is already loaded in memory, then a reference is provided. Else, the assets folder is searched for a valid texture file with a matching name and then loaded.