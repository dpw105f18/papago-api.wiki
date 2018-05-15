## Get height of surface
```c++
size_t getHeight()
```
### Returns
Returns width of surface.

## Example of getHeight
```c++
#include "isurface.hpp"

int main()
{
   auto hwnd = someMethodForWindowHandleSetup();
   auto surface = ISurface::createWin32Surface(800, 600, hwnd);

   //surfaceHeight is set to 600
   auto surfaceHeight = surface->getHeight();
}
```