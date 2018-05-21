## Create a vertex buffer
```c++
template<typename T> unique_ptr<IBufferResource> createVertexBuffer(vector<T> vertex_data)
```

### Returns
Returns a unique pointer to an [[IBufferResource]] containing a vertex buffer

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| vertex_data | A vector which may consist of any type of data. Its contents are uploaded to the GPU as a vertex buffer.

### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory


## Example of createVertexBuffer
```c++
#include <vector>
#include "idevice.hpp"

struct vec2
{
   float x, y;
};

int main()
{

   /*
  setup code omitted
  */

  //Create a Vertex Buffer
  auto vertexBufferExample = device->createVertexBuffer(std::vector<vec3>
  {
     //Vertices for a triangle
     { 0.0 , -0.5, 0.5 },
     { 0.5 , 0.5, 0.5 },
     { -0.5 , 0.5, 0.5 }
  })
}
```