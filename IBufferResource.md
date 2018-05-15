defined in header `"ibufferresource.hpp"`

`class IBufferResource;`

IBufferResource is an interface to a buffer of data in the GPU.
This class is used to create both index and vertex buffers, but also static uniform buffers, which are bound to shaders. 

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[upload\|IBufferResource::upload]] | uploads data to the buffer |
| [[download\|IBufferResource::download]] | download the data from the buffer |
| [[inUse\|IBufferResource::inuse]] | tells if a buffer is currently being used by the GPU |

## Example
```C++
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

  auto vb = d->createVertexBuffer(v); // vb points to a vertex buffer
  auto ib = d->createIndexBuffer(i); // ib points to an index buffer
  auto ub = d->createUniformBuffer(64); // ub points to an uniform buffer with 64 bytes of storage
}
```