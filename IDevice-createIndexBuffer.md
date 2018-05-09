## EXAMPLE
unique_ptr\<IBufferResource\> createIndexBuffer\<uint32_t\>(vector\<uint32_t\> index_data)

| Parameter | Description |
| ------------- | ------------- |
| index_data | index_data is a vector which must consist of uint32 data type. Vertex_data data is turned into a buffer resource and then uploaded to the GPU. |

```c++
#include <vector>
#include "idevice.hpp"

struct vec2
{
   float x, y;
};

int main()
{

   auto hwnd = StartWindow(800, 600);
   auto surface = ISurface:createWin32Surface(800, 600, hwnd);

   //Find a GPU
   auto devices = IDevice::enumerateDevices(
      surface, 
      {} /*features*/,
      {} /*extensions*/);
   //Use the first GPU which is suitable
   auto& device = [0];

   //Create a Vertex Buffer
   auto vertexBufferExample = device->createVertexBuffer(std::vector<vec2>
   {
      //Vertices
      { -0.5 , -0.5 },
      { 0.0 , -0.5 },
      { 0.5 , 0.5 },
      { -0.5 , 0.5 }
   }
   
   //Create a Index Buffer
   auto indexBufferExample = device->createIndexBuffer(std::vector<uint32_t>
   {
      //Index buffer which arranges the vertices to form a square
      0, 1, 2
      2, 3, 0
   }
}
```