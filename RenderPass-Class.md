# RenderPass Class 
The RenderPass class is used to instantiate objects, which encapsulate a render state. 
At draw time, renderpasses are strung together in a renderer to define a rendering pipeline.

To instantiate a basic RenderPass call:

```c++
RenderPass(
    VertexShader                vertexShader,
    FragmentShader              fragmentShader);

```
* **vertexShader** is an object containing vertex shader byte code.
* **fragmentShader** is an object containing fragment shader byte code.

> We may later add constructors, allowing for geometry and tesselation shaders.

> At the moment we do not offer support for setting input to non-programmable stages.
