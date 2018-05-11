## EXAMPLE
unique_ptr\<IBufferResource\> createVertexBuffer(vector\<T\> vertex_data)

Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory

| Parameter | Description |
| ------------- | ------------- |
| vertex_data | vertex_data is a vector which may consist of any type of data. Vertex_data data is turned into a buffer resource and then uploaded to the GPU. |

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
      //Vertices for a triangle
      { 0.0 , -0.5 },
      { 0.5 , 0.5 },
      { -0.5 , 0.5 }
   }
}
```