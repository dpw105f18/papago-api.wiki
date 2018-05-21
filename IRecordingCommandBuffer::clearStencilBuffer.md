This method is used to record a command for clearing a stencil buffer.

## Clear stencil buffer
```c++
IRecordingCommandBuffer& clearStencilBuffer(uint32_t value)
```
This method records a command for clearing the currently bound stencil buffer.

### Returns
Returns a reference to the [[IRecordingCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| value| Clear value of stencil buffer |

