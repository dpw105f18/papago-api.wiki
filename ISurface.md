defined in header `"isurface.hpp"`

`class ISurface;`

ISurface is an interface class for creating surfaces. The API does not support window creation, which means that the developers must create a window first and then make a surface with it. At the moment we only support surface creation with Win32 windows.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[getWidth\|ISurface::getWidth]] | Returns the width of the surface |
| [[getHeight\|ISurface::getHeight]] | Returns the height of the surface |
| [[createWin32Surface\|ISurface::createWin32Surface]] | Creates a Window Surface of type Win32 |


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
  auto s = ISurface::createWin32Surface(
    WIDTH, HEIGHT, 
    hWnd);
```