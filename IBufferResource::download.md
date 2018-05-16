## Download data from a buffer resource on the GPU
```c++
template<typename T> vector<T> download()
```
Copies the data from the buffer into a vector and returns the vector.

### Return
A std::vector filled with the data from the buffer formatted as type T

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
  auto res = ub->download<int>();
  for(auto x : res){
    std::cout << x << std::endl;
  }
}
```

output
```
0
1
2
3
4
5
6
7
8
9
```
