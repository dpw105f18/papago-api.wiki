## EXAMPLE
unique_ptr\<ISwapchain\> createSwapChain(Format format, size_t framebufferCount, PresentMode prefferedPresentMode)

| Parameter | Description |
| ------------- | ------------- |
| format               | specifies in which format the framebuffers in the swapchain will be contained.|
| framebufferCount     | specifies how many framebuffers the swapchain will contain.|
| preferredPresentMode | is an Enum which specifies the PresentMode to be used.|

Example of createSwapchain

```c++
#include "idevice.hpp"
#include "api_enums.hpp"

int main()
{
   //Enable the SwapChain extension
   IDevice::Extensions extensions;
   extensions.swapchain = true;

   //Search for GPUs that supports the use of SwapChains
   auto devices = IDevice::enumerateDevices(
      {} /*surface*/, 
      {}/* features */, ¨
      extensions);
   //Choose the first GPU which supports SwapChains
   auto& device = [0];

   //Create a SwapChain
   auto swapChain = device->createSwapChain(Format::eR8G8B8A8Unorm, Format::eD32Sfloat, 3, IDevice::PresentMode::eMailbox);
}
```