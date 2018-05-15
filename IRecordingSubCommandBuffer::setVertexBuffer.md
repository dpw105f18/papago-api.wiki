## Record the setting of a vertex buffer to use for coming draw calls
```c++
IRecordingSubCommandBuffer& setVertexBuffer(IBufferResource& vertexBuffer)
```

### Returns
Returns a reference to the IRecordingSubCommandBuffer, which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| IBufferResource& vertexBuffer| Vertex buffer to bind to state |
