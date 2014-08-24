### Overview

The **TextureFactory** handles all texture creation requests. A system of **[TextureModule](TextureModule)** objects handle each specific texture format. 

### Usage

During typical usage of the Ocular Engine, the **TextureFactory** should never be directly created or invoked. It's functionality should be accessed through the **[TextureManager](TextureManager)**.