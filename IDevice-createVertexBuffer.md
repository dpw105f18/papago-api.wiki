## EXAMPLE
unique_ptr\<IBufferResource\> createVertexBuffer(vector\<T\> vertex_data)

| Parameter | Description |
| ------------- | ------------- |
| vertex_data | vertex_data is a vector which may consist of any type of data. Vertex_data data is turned into a buffer resource and then uploaded to the GPU. |

```c++
#include "idevice.hpp"
#include "api_enums.hpp"

struct Vertex
{
   vec3 m_position;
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
   auto vertexBufferExample = device->createVertexBuffer(std::vector<Vertex>
   {
      { -0.5 , -0.5, 0.5 },
      { -0.5 , 0.5, 0.5 },
      { 0.5 , 0.5, 0.5 }
   }
}
```