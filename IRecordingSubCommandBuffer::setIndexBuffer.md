## Record the setting of a index buffer to use for coming draw calls
```c++
IRecordingSubCommandBuffer& setIndexBuffer(IBufferResource& indexBuffer)
```

### Returns
Returns a reference to the [[IRecordingSubCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| [[IBufferResource]]& indexBuffer| Index buffer to bind to state |