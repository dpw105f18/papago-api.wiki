## Get height of surface
```c++
size_t getHeight()
```
### Returns
Returns height of surface, which is smaller than the height of the window given.

## Example of getHeight
```c++
#include "isurface.hpp"

int main()
{
   auto hwnd = someMethodForWindowHandleSetup();
   auto surface = ISurface::createWin32Surface(800, 600, hwnd);

   auto surfaceHeight = surface->getHeight();
}
```