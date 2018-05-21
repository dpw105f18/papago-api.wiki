## Rendering to image in swapchain
```c++
void record(IRenderPass& renderpass, ISwapchain& swaphain, std::function<void(IRecordingCommandBuffer&)> func)
```
Note: The commands recorded in func will only be recorded with a single image from the swapchain as its framebuffer.

Note: Calling record multiple times overrides the previous recordings.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass| [[IRenderpass]]  describing render state|
| swapchain|  [[ISwapchain]] to draw to |
| func | Lambda expression to record commands. Please see [[IRecordingCommandBuffer]] |

## Rendering to a color buffer
```c++
void record(IRenderPass& renderpass, IImageResource& target, std::function<void(IRecordingCommandBuffer&)> func)
```
### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass| [[IRenderpass]] describing render state|
| target|  [[IColorResource]] to draw to |
| func| Lambda expression to record commands. Please see [IRecordingCommandBuffer](https://github.com/dpw105f18/papago-api/wiki/IRecordingCommandBuffer) |

## Rendering to a color buffer and a depth/stencil buffer
```c++
void record(IRenderPass&, IImageResource& color, IImageResource& depth, std::function<void(IRecordingCommandBuffer&)>)
```
### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass| [[IRenderpass]] describing render state|
| color|  [[IColorResource]] to draw to |
| depth| [[IBufferResource]] to draw depth information to |
| func| Lambda expression to record commands. Please see [IRecordingCommandBuffer](https://github.com/dpw105f18/papago-api/wiki/IRecordingCommandBuffer) |