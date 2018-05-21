This method is used to record a command for clearing a depth/stencil buffer.

## Clear the combined depth/stencil buffer
```c++
IRecordingCommandBuffer& clearDepthStencilBuffer(float depth, uint32_t stencil)
```
The method is used to clear the depth/stencil buffer. For the depth buffer, a value of 1.0f is considered 'clear'.

### Returns
Returns a reference to the [[IRecordingCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| depth | Clear value of bound depth buffer between 0.0f and 1.0f |
| stencil| Clear value of stencil buffer |

