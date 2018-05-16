## Create a shader program
```c++
unique_ptr<IShaderProgram> createShaderProgram (IVertexShader &vertexShader, IFragmentShader &fragmentShader)
```

### Returns
Returns a unique pointer to an IShaderProgram

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| vertexShader | vertexShader is a shader program contained in byte format, its used to create a full shaderprogram that is to be used in a renderpass. |
| fragmentShader | fragmentShader is a shader program contained in byte format, its used used to create a full shaderprogram that is to be used in a renderpass. |

## Example of createShaderProgram
```c++
#include "isurface.hpp"
#include "idevice.hpp"
#include "parser.hpp"
#include "ishader_program.hpp"

int main()
{

   auto hwnd = StartWindow(800, 600);
   auto surface = ISurface:createWin32Surface(800, 600, hwnd);

   //Search for GPUs
   auto devices = IDevice::enumerateDevices(
      surface, 
      {} /*features*/,
      {} /*extensions*/);
   //Choose the first GPU
   auto& device = devices[0];

   //Find the GLSL-SPIRV compiler
   auto parser = Parser("[Path to VulkanSDK]/VulkanSDK/1.0.65.0/Bin32/glslangValidator.exe");

   //Compile the vertex and fragment shader from GLSL to SPIRV and store it in memory
   auto vertexShader = parser.compileVertexShader(readFile("shader/vertexShader.vert"),"main");
   auto fragmentShader = parser.compileFragmentShader(readFile("shader/fragmentShader.frag"),"main");
   //Use the vertex and fragment shader to create a complete shader program. This will be later used during render passes.
   auto shaderProgram = device->createShaderProgram(*vertexShader, *fragmentShader);
}
```
