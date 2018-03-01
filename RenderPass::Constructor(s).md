```c++
RenderPass(
    VertexShader                vertexShader,
    FragmentShader              fragmentShader);
```
* **vertexShader** is an object containing vertex shader byte code.
* **fragmentShader** is an object containing fragment shader byte code.

> We may later add constructors, allowing for geometry and tesselation shaders.