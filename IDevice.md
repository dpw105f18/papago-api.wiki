IDevice is an interface which grants use of a GPU on a given computer. It is used for creaing Vertex, Index, Uniform and Command buffers, Textures, texture Samplers, Graphicsqueues and Renderpasses.

Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory

It has the following functions available to developers:
## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[createSwapChain\|IDevice/createSwapChain]] | Creates a swapchain |
| [[createVertexBuffer\|IDevice/createVertexBuffer]] | Creates a vertex buffer |
| [[createIndexBuffer\|IDevice/createIndexBuffer]] | Creates a index buffer |
| [[createUniformBuffer\|IDevice/createUniformBuffer]] | Creates a uniform buffer |
| [[createTextureSamplerD1-3\|IDevice/createTextureSamplerD]] | Creates a 1, 2 or 3 dimensional texture sampler |
| [[createTexture2D\|IDevice/createTexture2D]] | Creates a 2 dimensional texture |
| [[createCommandBuffer\|IDevice/createCommandBuffer]] | Creates a commandbuffer |
| [[createShaderProgram\|IDevice/createShaderProgram]] | Creates a shader program |
| [[createRenderPass\|IDevice/createRenderPass]] | Creates a renderpass |
| [[createGraphicsQueue\|IDevice/createGraphicsQueue]] | Creates a graphicsqueue |