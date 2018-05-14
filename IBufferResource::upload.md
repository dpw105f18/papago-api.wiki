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