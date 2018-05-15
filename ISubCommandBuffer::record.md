## Record commands for rendering to image
```c++
void record(IRenderPass& renderpass, std::function<void(IRecordingSubCommandBuffer&)> func)
```

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass | Renderpass describing the render state.
| func| Lambda expression to record commands. Please see [ISubRecordingCommandBuffer](https://github.com/dpw105f18/papago-api/wiki/ISubRecordingCommandBuffer) |