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

#define HEIGHT = 600;
#define WIDTH = 800;

struct V { float x, y, z; }

const std::vector<V> v {
  {-0.5, -0.5, 0.0},
  {-0.5,  0.5, 0.0},
  { 0.5,  0.5, 0.0},
  { 0.5, -0.5, 0.0}
};

const std::vector<unsigned int> i {
   0, 1, 2,
   0, 2, 3
};

constexpr auto windowClassName = TEXT("MyClassName");
constexpr auto windowName = TEXT("MyWindowName");

HWND create_window(size_t w, size_t h){
  auto hInstance = GetModuleHandle(nullptr);

  WNDCLASSEX wc = {};
  wc.cbSize = sizeof(WNDCLASSEX);
  wc.style = CS_HREDRAW | CS_VREDRAW;
  wc.lpfnWndProc = wndProc;
  wc.hInstance = hInstance;
  wc.lpszClassName = windowClassName;

  RegisterClassEx(&wc);

  return CreateWindowEx(0,
    windowClassName,
    windowName,
    WS_OVERLAPPEDWINDOW,
    CW_USEDEFAULT, CW_USEDEFAULT,
    w, h,
    nullptr, nullptr,
    hInstance, nullptr);
}

int main() {
  HWND hWnd = create_window(WIDTH, HEIGHT);
  auto s = ISurface::createWin32Surface(
    WIDTH, HEIGHT, 
    hWnd);
  auto vs = IDevice::enumerateDevices(
    *s, 
    {} /* features */, 
    {} /* extensions */);
  auto& d = devices[0]; 

  auto ub = d->createUniformBuffer(64); // ub points to an uniform buffer with 64 bytes of storage
  std::vector<int> data { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
  if(!ub->inUse) ub->upload(data); // only upload if not in use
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