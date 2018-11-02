The engine is made to be multiplatform and is able to support multiple rendering engines. 

## Supported Platforms and Rendering Engines
### Platforms
Platform | Status
---|---
Windows | Supported
OSX | Not Supported
Linux | Not Supported
Android | Not Supported
iOS | Not Supported

### Rendering Engines
Rendering engine | Status
---|---
OpenGL | Supported
DirectX | Not Supported
Vulkan | Not Supported
Metal | Not Supported
Mantle | Not Supported

## Supporting a different platform
If you want to support an currently unsupported platform you need to implement the following classes for your platform of choice:
 - `Window`. This class creates a window on your current platform. See [Win32Window](https://github.com/folkerthoogenraad/ApryxEngine2/blob/master/ApryxEngine/src/win32/Win32Window.cpp) for more info
 - `Context`. This class handles all the resources and resource loading on the given platform.See [Win32Context](https://github.com/folkerthoogenraad/ApryxEngine2/blob/master/ApryxEngine/src/win32/Win32Context.cpp) for more info

## Supporting a different rendering engine
If you want to support an currently unsupported rendering engine you need to implement the following classes into your platform:
 - `Graphics2D`
 - `Texture`
 - `Surface`

There is a bit more to it, though, so I'm not quite sure how this should work yet, because the platform layer also initializes the rendering engine. This should be changed someday, but won't soon.