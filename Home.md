# Welcome to the papago-api wiki!
We are building an API on top of Vulkan to rival OpenGL, while still keeping that Vulkan flavor.
The goal of the API is to be a proof of concept, showing that it is possible to build a functional API on top of Vulkan, which can be used for general graphics programming. 

## Status
The API does not include all common graphics API features yet. We have attempted to list these below:
* Usage of the Stencil buffer.
* Configuration of fixed-function pipeline state like rasterizer and output merger state.
* Tesselation, Geometry and Compute shaders are not supported.

## Classes
* [[IDevice|IDevice]]
* [[ISurface|ISurface]]

* Resources
  * [[IBufferResource|IBufferResource]]
  * [[IDynamicBufferResource|IDynamicBufferResource]]
  * [[IImageResource|IImageResource]]
  * [[ISampler|ISampler]]
  * [[ISwapChain|ISwapChain]]

* Command Submission and Execution
  * [[ICommandBuffer|ICommandBuffer]]
  * [[IRecordingCommandBuffer|IRecordingCommandBuffer]]
  * [[ISubommandBuffer|ISubCommandBuffer]]
  * [[IRecordingSubCommandBuffer|IRecordingSubCommandBuffer]]
  * [[IGraphicsQueue|IGraphicsQueue]]
  * [[IRenderPass|IRenderPass]]

* Shader Management
  * [[Parser|Parser]]
  * [[IShader|IShader]]
  * [[IShaderProgram|IShaderProgram]]
  
## Examples
* [[Single Triangle|Triangle]] (Not yet implemented)
* [[Textured Cubes With Sequential Command Submission| Textured Cubes Sequential]] (Not yet implemented)
* [[Texture Cubes With Parallel Command Submission|Textured Cubes Parallel]] (Not yet implemented)
* [[Shadow Mapping Of Cubes|Shadow Mapping]] (Not yet implemented)


