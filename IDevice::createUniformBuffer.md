## Create a uniform buffer.
```c++
unique_ptr<IBufferResource> createUniformBuffer(size_t size)
```
### Returns
Returns a unique pointer to an IBufferResource containing a uniform buffer

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| size | specifies how much space the uniformBuffer will take |

### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory

## Example of createUniformBuffer
```c++
#include "idevice.hpp"

struct vec2
{
   float x, y;
};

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
   auto& device = devices[0];

   //Create a uniform buffer, it can then have data uploaded to it and be bound as a shader parameter.
   auto uniformBufferExample = device->createUniformBuffer(sizeof(vec2));
}
```