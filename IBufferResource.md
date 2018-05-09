defined in header `"ibufferresource.hpp"`

`class IBufferResource;`

IBufferResource is an interface to a buffer in the GPU.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[upload\|IBufferResource/upload]] | uploads data to the buffer |
| [[download\|IBufferResource/download]] | download the data from the buffer |
| [[inUse\|IBufferResource/inuse]] | tells if a buffer is currently being used by the GPU |

## Example
```C++
#include <vector>
#include <windows.h>
#include "idevice.hpp"
#include "ibufferrsource.hpp"
#include "isurface.hpp"

constexpr size_t window_height = 600;
constexpr size_t window_width = 800;

struct Vertex { float x, y, z; }

const std::vector<Vertex> verticies {
  {-0.5, -0.5, 0.0},
  {-0.5,  0.5, 0.0},
  { 0.5,  0.5, 0.0},
  { 0.5, -0.5, 0.0}
};

const std::vector<unsigned int> indices {
   0, 1, 2,
   0, 2, 3
};

constexpr auto windowClassName = TEXT("MyClassName");
constexpr auto windowName = TEXT("MyWindowName");

HWND create_window(size_t width, size_t height){
  HINSTANCE hInstance = GetModuleHandle(nullptr);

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
    width, height,
    nullptr, nullptr,
    hInstance, nullptr);
}

int main() {
  HWND hWnd = create_window(window_width, window_height);
  std::unique_ptr<ISurface> surface = ISurface::createWin32Surface(
    window_width, window_height, 
    hWnd);
  std::vector<std::unique_ptr<IDevice>> devices = IDevice::enumerateDevices(
    *surface, 
    {} /* features */, 
    {} /* extensions */);
  std::unique_ptr<IDevice>& device = devices[0];

  std::unique_ptr<IBufferResource> vertex_buffer = device->createVertexBuffer(vertices);
  std::unique_ptr<IBufferResource> index_buffer = device->createIndexBuffer(indices);
}
```