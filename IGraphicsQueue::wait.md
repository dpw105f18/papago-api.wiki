Waits for all submitted [[ICommandBuffers|ICommandBuffer]] to be done executing.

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
  std::unique_ptr<IDevice>& d = /* get device */; 
  std::unique_ptr<ISwapchain> sc = /* create swapchain */
  std::unique_ptr<IGraphicsQueue> gq = d->createGraphicsQueue(*sc);
  gq->wait(); // Nothing is currently submitted, this should return immediatly
}
```