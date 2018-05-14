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
  * [[ISubRecordingCommandBuffer|ISubRecordingCommandBuffer]]
  * [[IGraphicsQueue|IGraphicsQueue]]
  * [[IRenderPass|IRenderPass]]

* Shader Management
  * [[Parser|Parser]]
  * [[IShader|IShader]]
  * [[IShaderProgram|IShaderProgram]]
  
## Examples
* [[Shadow Mapping|Shadow Mapping]] (Not yet implemented) [severly outdated]


