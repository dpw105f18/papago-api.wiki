## Get width of surface
```c++
size_t getWidth()
```
### Returns
Returns width of surface

## Example of getWidth
```c++
#include "isurface.hpp"

int main()
{
   auto hwnd = someMethodForWindowHandleSetup();
   auto surface = ISurface::createWin32Surface(800, 600, hwnd);

   //surfaceWidth is set to 800
   auto surfaceWidth = surface->getWidth();
}
```
