## Create a renderpass which only functions with a colour buffer
```c++
unique_ptr<IRenderPass> createRenderPass (IShaderProgram & program, uint32_t width, uint32_t height, Format colorFormat)
```
### Returns
Returns a unique pointer to an [[IRenderPass]]. 

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| program | contains all shaders that are to be used in this renderpass |
| width| the width of the viewport and scissor rectangle |
| height| the height of the viewport and scissor rectangle |
| colorFormat| the format of the color buffer |

## Create a renderpass which functions with a colour buffer and depth/stencil buffer
```c++
unique_ptr<IRenderPass> createRenderPass (IShaderProgram & program, uint32_t width, uint32_t height, Format colorFormat, Format depthFormat)
```
### Returns
Returns a unique pointer to an IRenderPass. 

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| program | contains all shaders that are to be used in this renderpass |
| width| the width of the viewport and scissor rectangle |
| height| the height of the viewport and scissor rectangle |
| colorFormat| the format of the color buffer |
| depthFormat| the format of the depth and/or stencil buffer |

