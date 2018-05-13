## EXAMPLES

### Rendering to image in swapchain
void record(IRenderPass& renderpass, ISwapchain& swaphain, std::function<void(IRecordingCommandBuffer&)> func)

| Parameter | Description |
| ------------- | ------------- |
| renderpass| Renderpass  describing render state|
| swapchain|  Swapchain to draw to |
| func| Lambda expression to record commands. Please see IRecordingCommandBuffer |

### Rendering to individual color buffers
void record(IRenderPass& renderpass, IImageResource& target, std::function<void(IRecordingCommandBuffer&)> func)


| Parameter | Description |
| ------------- | ------------- |
| renderpass| Renderpass  describing render state|
| target|  color buffer to draw to |
| func| Lambda expression to record commands. Please see IRecordingCommandBuffer |

### Rendering to individual color and depth buffers
void record(IRenderPass&, IImageResource& color, IImageResource& depth, std::function<void(IRecordingCommandBuffer&)>)


| Parameter | Description |
| ------------- | ------------- |
| renderpass| Renderpass  describing render state|
| color|  color buffer to draw to |
| depth| depth buffer to draw to |
| func| Lambda expression to record commands. Please see IRecordingCommandBuffer |