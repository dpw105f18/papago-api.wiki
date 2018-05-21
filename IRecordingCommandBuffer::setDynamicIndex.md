## Set dynamic index of dynamic resource
```c++
IRecordingCommandBuffer& setDynamicIndex(const std::string & uniformName, size_t index)
```
This method records a command for updating the index of the sub resource pointed to in a dynamic buffer.

### Returns
Returns a reference to the [[IRecordingCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| uniformName| The name of the uniform |
| index | The index into the [[IDynamicBufferResource]] bound on the current [[IRenderPass]] to the uniform with uniformName |

