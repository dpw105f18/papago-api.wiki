`size_t getNextFrameIndex()`

Retrieves the index of the frame to be presented.
`IGraphicsQueue::present()` must be called between calls to this function, and this function must be called before the first call to `IGraphicsQueue::present()`.
Calling this function more than one time per frame results in undefined behavior.

### Return
the index of the next frame to be rendered. 

Exception Type | Error Code | Description
---|---|---
std::system_error | -1 | out of host memory
std::system_error | -2 | out of device memory
std::system_error | -4 | device lost
std::system_error | -1000001004 | out of date, the surface has changed and the current setup is no longer able to present to it
std::system_error | -1000000000 | surface lost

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
  auto f = gq->getNextFrameIndex();
}
```