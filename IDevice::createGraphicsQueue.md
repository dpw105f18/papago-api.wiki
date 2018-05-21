## Create a graphicsqueue
```c++
unique_ptr<IGraphicsQueue> createGraphicsQueue(ISwapchain& swapChain)
```

### Returns
Returns a unique pointer to an [[IGraphicsQueue]].

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| swapChain | [[ISwapchain]] used to associate it with a graphicsqueue. |

## Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory
std::runtime_error|"Unknown presentmode"|a non supported presentmode was used

## Example of createGraphicsQueue
```c++
#include "isurface.hpp"
#include "idevice.hpp"
#include "api_enums.hpp"
#include "iswapchain.hpp"

int main()
{
   /*
   setup code omitted
   */
   unique_ptr<ISwapchain> swapChain = // create swap chain

   //Create a graphics queue, which is used to execute commands.
   auto graphicsQueue = device->createGraphicsQueue(*swapChain);
}
```