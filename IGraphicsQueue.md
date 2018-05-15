defined in header `"igraphics_queue.hpp"`

`class IGraphicsQueue;`

IGraphicsQueue is an interface to the queue used by the GPU.
To execute the commands stored in an ICommandBuffer, it must be submitted for execution on the queue.
Thus, the commands recorded have no effect before being executed on the queue.
This however allows the command buffers to be reused across many different frames, which combats CPU-boundness.


## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[submitCommands\|IGraphicsQueue::submitCommands]] | submit commands to the graphics queue and execute them |
| [[present\|IGraphicsQueue::present]] | present the current framebuffer |
| [[getLastRenderedImage\|IGraphicsQueue::getLastRenderedImage]] | get access to the color buffer rendered to last|
| [[getLastRenderedDepthBuffer\|IGraphicsQueue::getLastRenderedDepthBuffer]] | get access to the depth buffer rendered to last|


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
}
```