## Rendering to image in swapchain
```c++
void record(IRenderPass& renderpass, ISwapchain& swaphain, std::function<void(IRecordingCommandBuffer&)> func)
```
### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass| Renderpass  describing render state|
| swapchain|  Swapchain to draw to |
| func| Lambda expression to record commands. Please see [IRecordingCommandBuffer](https://github.com/dpw105f18/papago-api/wiki/IRecordingCommandBuffer) |

## Rendering to individual color buffers
```c++
void record(IRenderPass& renderpass, IImageResource& target, std::function<void(IRecordingCommandBuffer&)> func)
```
### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass| Renderpass describing render state|
| target|  Color buffer to draw to |
| func| Lambda expression to record commands. Please see [IRecordingCommandBuffer](https://github.com/dpw105f18/papago-api/wiki/IRecordingCommandBuffer) |

## Rendering to individual color and depth buffers
```c++
void record(IRenderPass&, IImageResource& color, IImageResource& depth, std::function<void(IRecordingCommandBuffer&)>)
```
### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass| Renderpass describing render state|
| color|  Color buffer to draw to |
| depth| Depth buffer to draw to |
| func| Lambda expression to record commands. Please see [IRecordingCommandBuffer](https://github.com/dpw105f18/papago-api/wiki/IRecordingCommandBuffer) |