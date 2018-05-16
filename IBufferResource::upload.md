## Upload data to buffer resource
```c++
template<typename T> void IBufferResource::upload(const vector<T>& data);
```
Copies the data from the vector into the buffer.

| Parameter | Description |
| ------------- | ------------- |
| data | The data in the vector will be uploaded to the GPU |

## Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory

## Example
```C++
#include <iostream>
#include <vector>
#include <windows.h>
#include "idevice.hpp"
#include "ibufferrsource.hpp"
#include "isurface.hpp"

int main() {
  /*
  setup code omitted
  */

  auto ub = device->createUniformBuffer(64); // ub points to an uniform buffer with 64 bytes of storage
  std::vector<int> data { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
  ub->upload(data);
}
```