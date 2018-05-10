## EXAMPLE
unique_ptr\<ISwapchain\> createSwapChain(Format format, size_t framebufferCount, PresentMode prefferedPresentMode)

Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory
std::runtime_error|"Unknown presentmode"|a non supported presentmode was used


| Parameter | Description |
| ------------- | ------------- |
| format               | specifies in which format the framebuffers in the swapchain will be contained.|
| framebufferCount     | specifies how many framebuffers the swapchain will contain.|
| preferredPresentMode | is an Enum which specifies the PresentMode to be used.|

Example of createSwapchain

```c++
#include "isurface.hpp"
#include "idevice.hpp"
#include "api_enums.hpp"
#include "iswapchain.hpp"
#include "ishader_program.hpp"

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
   auto& device = [0];

   //Create a SwapChain
   auto swapChain = device->createSwapChain(Format::eR8G8B8A8Unorm, Format::eD32Sfloat, 3, IDevice::PresentMode::eMailbox);
   //Get the path to the GLSL-SPIRV compiler
   auto parser = Parser("[Filepath to VulkanSDK]/VulkanSDK/1.0.65.0/Bin32/glslangValidator.exe");

   //Compilation of shaders
   auto vertexShader = parser.compileVertexShader(readFile("shader/vertexShader.vert"), "main");
   auto fragmentShader = parser.compileVertexShader(readFile("shader/fragmentShader.frag"), "main");
   //Creation of shader program
   auto shaderProgram = device->createShaderProgram(*vertexShader, *fragmentShader);
   //Creation of RenderPass: This is where the getters from ISwapChain become useful.
   auto renderPass = device->createRenderPass(*shaderProgram, swpaChain->getWidth(), swapChain->getHeight(), swapChain->getFormat(), Format::eD32Sfloat);
}
```