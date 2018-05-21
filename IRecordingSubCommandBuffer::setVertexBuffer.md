## Record the setting of a vertex buffer to use for coming draw calls
```c++
IRecordingSubCommandBuffer& setVertexBuffer(IBufferResource& vertexBuffer)
```
Note that the format of the vertex buffer must fit with the shader. So if the shader expects a vec3 position and vec2 uv, then you must submit a buffer containing (vec3, vec2) or equivalent elements. 

### Returns
Returns a reference to the [[IRecordingSubCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| [[IBufferResource]]& vertexBuffer| Vertex buffer to bind to state |
