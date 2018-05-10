## EXAMPLE
unique_ptr\<IShaderProgram\> createShaderProgram (IVertexShader &vertexShader, IFragmentShader &fragmentShader)

| Parameter | Description |
| ------------- | ------------- |
| vertexShader | vertexShader is a shader program contained in byte format, its used to create a full shaderprogram that is to be used in a renderpass. |
| fragmentShader | fragmentShader is a shader program contained in byte format, its used used to create a full shaderprogram that is to be used in a renderpass. |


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

int main()
{

   auto hwnd = StartWindow(800, 600);
   auto surface = ISurface:createWin32Surface(800, 600, hwnd);

   //Search for GPUs that supports the use of SwapChains
   auto devices = IDevice::enumerateDevices(
      surface, 
      {} /*features*/,
      {} /*extensions*/);
   //Choose the first GPU which supports SwapChains
   auto& device = [0];

   //Find the GLSL-SPIRV compiler
   auto parser = Parser("[Path to VulkanSDK]/VulkanSDK/1.0.65.0/Bin32/glslangValidator.exe");

   //Compile the vertex and fragment shader from GLSL to SPIRV and store it in memory
   auto vertexShader = parser.compileVertexShader(readFile("shader/vertexShader.vert"),"main");
   auto fragmentShader = parser.compileFragmentShader(readFile("shader/fragmentShader.frag"),"main");
   //Use the vertex and fragment shader to create a complete shader program. This will be later used during render passes.
   auto shaderProgram = device->createShaderProgram(*vertexShader, *fragmentShader);
}
```
