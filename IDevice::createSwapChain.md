## Swapchain with only colour buffer
```c++
unique_ptr<ISwapchain> createSwapChain(Format format, size_t framebufferCount, PresentMode prefferedPresentMode);
```
### Returns
Returns a unique pointer to an ISwapchain object

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| format               | specifies the format of color buffers contained within the swapchain.|
| framebufferCount     | specifies how many framebuffers the swapchain will contain.|
| preferredPresentMode | is an Enum which specifies the PresentMode to be used.|

### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory
std::runtime_error|"Unknown presentmode"|a non supported presentmode was used

## Swapchain with colour buffer and depth/stencil buffer
```c++
std::unique_ptr<ISwapchain> createSwapChain(Format colorFormat, Format depthStencilFormat, size_t framebufferCount, PresentMode prefferedPresentMode);
```
### Returns
Returns a unique pointer to an ISwapchain object

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| colorFormat          | specifies the format of color buffers contained within the swapchain.|
| depthStencilFormat   | specifies the format of depth/stencil buffers contained within the swapchain.|
| framebufferCount     | specifies how many framebuffers the swapchain will contain.|
| preferredPresentMode | is an Enum which specifies the PresentMode to be used.|

### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory
std::runtime_error|"Unknown presentmode"|a non supported presentmode was used


## Example of createSwapchain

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
   auto swapChain = device->createSwapChain(Format::eR8G8B8A8Unorm, Format::eD32Sfloat, 3, IDevice::PresentMode::eMailbox);
}
```