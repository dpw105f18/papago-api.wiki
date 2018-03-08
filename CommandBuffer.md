
***
Contains GPU commands, which are later executed according to the submission sequence.



## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[Constructors\|CommandBuffer::Constructor(s)]] | CommandBuffer Constructor(s) |
| [[setPrimitiveTopology\|CommandBuffer/setPrimitiveTopology]] | Sets toplology of primitives |
| [[setDepthBuffer\|CommandBuffer/setDepthBuffer]] | Sets depth buffer used |
| [[clearDepthBuffer\|CommandBuffer/clearDepthBuffer]] | Clear depth buffer contents |
| [[setDepthTest\|CommandBuffer/clearDepthBuffer]] | Sets depth test condition |
| [[GetNextSubCommandBuffer\|CommandBuffer/GetNextSubCommandBuffer]] | Instantiate new sub buffer |
| [[setUniform\|CommandBuffer/setUniform]] | Binds uniform parameter |
| [[setInput\|CommandBuffer/setInput]] | Binds per vertex input |
| [[setIndexBuffer\|CommandBuffer/setIndexBuffer]] | Set index buffer |
| [[drawInstanced\|CommandBuffer/draw]] | Draw directly from vertex buffer |
| [[drawInstanced\|CommandBuffer/drawInstanced]] | Draw using index buffer |
| [[close\|CommandBuffer/close]] | Close command buffer |


> At the moment we do not offer support for setting input to non-programmable stages.
