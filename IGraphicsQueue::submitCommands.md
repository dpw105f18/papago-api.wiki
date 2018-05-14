## Submit commands to queue through command buffers
```C++
void IGraphicsQueue::submitCommands(
  const std::vector<std::reference_wrapper<ICommandBuffer>>& commands)
```

Parameter | Type | Description
---|---|---
commands | const std::vector<std::reference_wrapper\<ICommandBuffer\>>& | A collection of command buffers to submit to the queue

Submits a collection of commandbuffers to the queue to be executed. 
These commandbuffers must have been recorded before submitting or the behaviour is undefined.

## Exceptions
Exception Type | Error Code | Description
---|---|---
std::system_error | -1 | out of host memory
std::system_error | -2 | out of device memory
std::system_error | -4 | device lost

## Example
```C++
#include <vector>
#include <windows.h>
#include "idevice.hpp"
#include "ibufferrsource.hpp"
#include "isurface.hpp"

#define HEIGHT = 600;
#define WIDTH = 800;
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

const char* VertexShader = 
"#version 450\n"
"#extension GL_ARB_separate_shader_objects : enable\n"
"void main() { gl_Position = vec4(0.0, 0.0, 0.0, 1.0); }";

const char* FragmentShader = 
"#version 450\n"
"#extension GL_ARB_separate_shader_objects : enable\n"
"void main() { gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0); }";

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
  auto fi = gq->getNextFrameIndex();
  auto cb = d->createCommandBuffer(Usage::eReset);
  auto vertexShader = parser.compileVertexShader(VertexShader, "main");
  auto fragmentShader = parser.compileFragmentShader(FragmentShader, "main");
  auto sp = d->createShaderProgram(*vertexShader, *fragmentShader);
  auto rp = d->createRenderPass(*sp, WIDTH, HEIGHT, Format::eR8G8B8A8Unorm, true);
  cb->record(rp, sc, fi, [](IRecordingCommandBuffer& rcb){
    rcb.draw(3);
  });
  gq->submitCommands({cb}); 
}
```