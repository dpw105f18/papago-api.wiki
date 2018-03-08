
***
The RenderPass class is used to instantiate objects, which encapsulate a render state. 
At draw time, renderpasses are strung together in a renderer to define a rendering pipeline.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[Constructors\|RenderPass::Constructor(s)]] | Renderpass Constructor(s) |
| [[GetNextCommandBuffer\|RenderPass/GetNextCommandBuffer]] | Creates a new command buffer in sequence. |

> At the moment we do not offer support for setting input to non-programmable stages.
