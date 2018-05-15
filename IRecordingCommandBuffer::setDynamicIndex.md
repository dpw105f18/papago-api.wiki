## Set dynamic index of dynamic resource
```c++
IRecordingCommandBuffer& setDynamicIndex(const std::string & uniformName, size_t index)
```
### Returns
Returns a reference to the IRecordingCommandBuffer, which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| uniformName| The name of the uniform |
| index| The index into the dynamic buffer bound on the current IRenderPass to the uniform with uniformName |

