## Create a 2 dimensional texture
```c++
unique_ptr<IImageResource> createTexture2D (size_t width, size_t height, Format format)
```
### Returns
Returns a unique pointer to an IImageResource containing a single 2D texture

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| width | specifies the width of the texture. |
| height | specifies the height of the texture. |
| format | which format the texture will be stored as |

### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory

## Example of createTexture2D
```c++
#include "idevice.hpp"
#include "api_enums.hpp"

int main()
{
   auto hwnd = StartWindow(800, 600);
   auto surface = ISurface:createWin32Surface(800, 600, hwnd);

   //Find a GPU
   auto devices = IDevice::enumerateDevices(
      surface, 
      {} /*features*/,
      {} /*extensions*/);
   //Use the first GPU which is suitable
   auto& device = [0];
   //create a 2D texture
   auto textureExample = device->createTexture2D(800, 600, Format::eR8G8B8A8Unorm);
}
```