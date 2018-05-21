## Get width of surface
```c++
size_t getWidth()
```
### Returns
Returns width of [[ISurface]], which is smaller than the width of the window given.

## Example of getWidth
```c++
#include "isurface.hpp"

int main()
{
   /*
    Creation of win32 window and hwnd omitted
   */
   auto surface = ISurface::createWin32Surface(800, 600, hwnd);

   auto surfaceWidth = surface->getWidth();
}
```
