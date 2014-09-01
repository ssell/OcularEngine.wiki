### Overview

A **Window** represents just that - a single window. Typical usage involves only a single window over the lifetime of the application. But some special circumstances may require additional windows (option/splash screens, multi-monitor rendering, etc.).

Each window has an associated [RenderContext](RenderContext).

### Usage

During typical usage of the Ocular Engine, the **Window** should never be directly created or invoked. Instead, it is created during engine initialization. Future additions will add support for more direct control over window creation.