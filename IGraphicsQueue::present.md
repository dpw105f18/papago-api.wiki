## Present drawn image to screen
```c++
void present(ISwapchain& swapchain)
```

| Parameter | Description |
| ------------- | ------------- |
| swapchain| The swapchain to present to. |

Executes the submitted command buffers and presents the result to the surface.
This method is not blocking, as the presenting is done on the GPU.
To ensure this operation is complete use `IGraphicsQueue::wait()`.
Presenting a [[ISwapchain]], this will automatically switch around the front and back buffers.

### Exceptions
Exception Type | Error Code | Description
---|---|---
std::system_error | -1 | out of host memory
std::system_error | -2 | out of device memory
std::system_error | -4 | device lost

## Example
```C++
#include <vector>
#include <windows.h>
#include "idevice.hpp"
#include "ibufferrsource.hpp"
#include "isurface.hpp"

int main() {
  /*
  setup code omitted
  */ 
  unique_ptr<ISwapChain> swapChain = // create swapchain
  auto graphicsQueue = device->createGraphicsQueue();
  
  auto commandBuffer = device->createCommandBuffer();
  /*
   Record into commandBuffer omitted
  */
  graphicsQueue->submitCommands({commandBuffer})
  graphicsQueue->present(*swapChain); // Presents first image of swap chain, which has been drawn to
}
```