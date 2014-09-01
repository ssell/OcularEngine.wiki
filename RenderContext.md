### Overview

A **RenderContext** houses the core DirectX/OpenGL constructs (Device, DeviceContext, primary back buffer, etc.). Each RenderContext is associated with a single [Window](Window).

### Usage

During typical usage of the Ocular Engine, the **RenderContext** should never be directly created. Instead, it is created during engine initialization.

A RenderContext may be retrieved by first querying for a Window from the main engine instance, and then accessing it's context instance. This is useful if you need direct access to a Device/DeviceContext/etc. for direct rendering control.