This method is used to record a command for clearing a depth buffer.

## Clear depth buffer
```c++
IRecordingCommandBuffer& clearDepthBuffer(float value) 
```
Records a command for clearing the currently bound depth buffer.
PapaGo uses 'less than' for depth blending, so a value of 1.0f results in a completely clear depth buffer.

### Returns
Returns a reference to the [[IRecordingCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| value | Clear value of bound depth buffer |

