## Present drawn image to screen
```c++
void present()
```

Executes the submitted command buffers and presents the result to the surface.
This method is not blocking, as the presenting is done on the GPU.
To ensure this operation is complete use `IGraphicsQueue::wait()`.
Presenting a swapchain, this will automatically switch around the front and back buffers.

### Exceptions
Exception Type | Error Code | Description
---|---|---
std::system_error | -1 | out of host memory
std::system_error | -2 | out of device memory
std::system_error | -4 | device lost

## Example of present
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
  IDevice::Extensions extensions {};
  extensions.swapchain = true;
  auto vs = IDevice::enumerateDevices(
    *s, 
    {} /* features */, 
    extensions);
  auto& d = devices[0]; 
  auto sc = d->createSwapChain(
    Format::eR8G8B8A8Unorm, 
    3, 
    IDevice::PresentMode::eMailbox);
  auto gq = d->createGraphicsQueue(*sc);
  gq->getNextFrameIndex();
  gq->present();
}
```