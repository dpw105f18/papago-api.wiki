# Welcome to the papago-api wiki!
This wiki is made in an attempt to implement this API in a documentation-first manner.
Thus not all features defined in this wiki are implemented at the current point in time.
We will make an effort to mark which features are implemented, and which aren't.

## Purpose and Design Goals
We are building an API on top of Vulkan to rival OpenGL, while still keeping that Vulkan flavor.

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


