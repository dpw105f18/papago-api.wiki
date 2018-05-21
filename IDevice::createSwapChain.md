## ISwapchain with only color buffer
```c++
unique_ptr<ISwapchain> createSwapChain(Format format, size_t framebufferCount, PresentMode prefferedPresentMode);
```
### Returns
Returns a unique pointer to an [[ISwapchain]] object

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| format               | specifies the [[format|Enums] of color buffers contained within the swapchain.|
| framebufferCount     | specifies how many framebuffers the swapchain will contain.|
| preferredPresentMode | is an Enum which specifies the PresentMode to be used.|

### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory
std::runtime_error|"Unknown presentmode"|a non supported presentmode was used

## ISwapchain with colour buffer and depth/stencil buffer
```c++
std::unique_ptr<ISwapchain> createSwapChain(Format colorFormat, Format depthStencilFormat, size_t framebufferCount, PresentMode prefferedPresentMode);
```
### Returns
Returns a unique pointer to an [[ISwapchain]] object

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| colorFormat          | specifies the [[format|Enums]] of color buffers contained within the swapchain.|
| depthStencilFormat   | specifies the [[format|Enums]] of depth/stencil buffers contained within the swapchain.|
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
  /*
  setup code omitted
  */

  //Create a SwapChain
  auto swapChain = device->createSwapChain(Format::eR8G8B8A8Unorm, Format::eD32Sfloat, 3, IDevice::PresentMode::eMailbox);
}
```