## Record commands for rendering to image
```c++
void record(
  IRenderPass& renderpass, 
  std::function<void(IRecordingSubCommandBuffer&)> func)
```

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| renderpass | [[IRenderpass]] describing the render state.
| func| Lambda expression to record commands. Please see [[IRecordingSubCommandBuffer]]. |