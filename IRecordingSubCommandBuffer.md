defined in header `"icommand_buffer.hpp"`

`class IRecordingSubCommandbuffer;`

A helper class that exposes the interface for recording data into the [[ISubCommandBuffers|ISubCommandBuffer]]. 

The commands recorded here are used to make actual draw calls, which execute the graphics pipeline.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[draw\|IRecordingSubCommandBuffer::draw]] | Record draw call |
| [[drawIndexed\|IRecordingSubCommandBuffer::drawIndexed]] | Record draw call with index buffer |
| [[setVertexBuffer\|IRecordingSubCommandBuffer::setVertexBuffer]] | Set vertex buffer to use |
| [[setIndexBuffer\|IRecordingSubCommandBuffer::setIndexBuffer]] | Set index buffer to use |
| [[setDynamicIndex\|IRecordingSubCommandBuffer::setDynamicIndex]] | Records the binding of which index in a IDynamicBuffer to use. |