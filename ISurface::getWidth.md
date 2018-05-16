## Get width of surface
```c++
size_t getWidth()
```
### Returns
Returns width of surface, which is smaller than the width of the window given.

## Example of getWidth
```c++
#include "isurface.hpp"

int main()
{
   auto hwnd = someMethodForWindowHandleSetup();
   auto surface = ISurface::createWin32Surface(800, 600, hwnd);

   auto surfaceWidth = surface->getWidth();
}
```
