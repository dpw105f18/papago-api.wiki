
***
The RenderPass class is used to instantiate objects, which encapsulate a render state. 
At draw time, renderpasses are strung together in a renderer to define a rendering pipeline.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[constructors\|RenderPass::constructor(s)]] | Renderpass Constructor(s) |
| [[getNextCommandBuffer\|RenderPass/getNextCommandBuffer]] | Creates a new command buffer in sequence. |

> At the moment we do not offer support for setting input to non-programmable stages.
