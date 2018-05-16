## Check if the resource currently being used by the GPU
```c++
bool IBufferResource::inUse()
```

Checks whether the buffer is currently in use by the GPU.
This should be called before uploading data to the buffer to make sure not to corrupt the data in the buffer while the GPU is using it.

A buffer is considered 'in use' when it is used in a render pass and that render pass and associated commands are being executed on the GPU.

### Return
true if the resource is currently in use; otherwise, false

## Exceptions
Exception Type | Error Code | Description
---|---|---
std::system_error|-1| out of host memory
std::system_error|-2| out of device memory
std::system_error|-4| device lost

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
  if(!ub->inUse){   // only upload if not in use
    ub->upload(data);
  }
}
```