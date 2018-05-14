## EXAMPLE
```c++
unique_ptr\<IShaderProgram\> createRenderPass (IShaderProgram & program, uint32_t width, uint32_t height, Format colorFormat)

unique_ptr\<IShaderProgram\> createRenderPass (IShaderProgram & program, uint32_t width, uint32_t height, Format colorFormat, Format depthFormat)
```
| Parameter | Description |
| ------------- | ------------- |
| program | contains all shaders that are to be used in this renderpass |
| width| the width of the viewport and scissor rectangle |
| height| the height of the viewport and scissor rectangle |
| colorFormat| the format of the color buffer |
| depthFormat| the format of the depth and/or stencil buffer |

