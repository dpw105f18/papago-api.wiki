## Create a Win32 surface and bind a handle
```c++
static unique_ptr<ISurface> createWin32Surface(size_t, size_t, HWND)
```

### Returns
Returns a unique pointer to a new ISurface

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| size_t | specifies the width of the surface.|
| size_t | specifies the height of the surface.|
| HWND | is a handle to the window, the window is intended to be used for presenting rendered images|

## Example of createWin32Surface
```C++
#include <windows.h>
#include "isurface.hpp"

#define HEIGHT = 600;
#define WIDTH = 800;

constexpr auto windowClassName = TEXT("MyClassName");
constexpr auto windowName = TEXT("MyWindowName");

//Non api-related method, only an example of how to create a window.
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
  auto surface = ISurface::createWin32Surface(
    WIDTH, HEIGHT, 
    hWnd);
}
```