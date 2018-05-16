## Create a graphicsqueue
```c++
unique_ptr<IGraphicsQueue> createGraphicsQueue(ISwapchain& swapChain)
```

### Returns
Returns a unique pointer to an IGraphicsQueue.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| swapChain | used to associate it with a graphicsqueue. |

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
auto hwnd = StartWindow(800, 600);
   auto surface = ISurface:createWin32Surface(800, 600, hwnd);

   //Enable the SwapChain extension
   IDevice::Extensions extensions;
   extensions.swapchain = true;

   //Search for GPUs that supports the use of SwapChains
   auto devices = IDevice::enumerateDevices(
      surface, 
      {} /*features*/,
      extensions);
   //Choose the first GPU which supports SwapChains
   auto& device = devices[0];

   //Create a SwapChain
   auto swapChain = device->createSwapChain(Format::eR8G8B8A8Unorm, Format::eD32Sfloat, 3, 
   IDevice::PresentMode::eMailbox);

   //Create a graphicsqueue, this will be later used during recording of commands.
   auto graphicsQueue = device->createGraphicsQueue(*swapChain);
}
```