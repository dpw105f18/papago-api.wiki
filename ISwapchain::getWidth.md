## Get width of swapchain

```c++
uint32_t getWidth()
```

### Returns
Returns width of [[ISwapchain]] color buffer.

## Example of getWidth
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

   //Create a SwapChain
   auto swapChain = device->createSwapChain(
     Format::eR8G8B8A8Unorm, 
     Format::eD32Sfloat, 
     3, 
     IDevice::PresentMode::eMailbox);
   
   //Get the width of the swapchain. This is used when creating creating a renderpass.
   auto swapchainWidth = swapChain->getWidth();
}