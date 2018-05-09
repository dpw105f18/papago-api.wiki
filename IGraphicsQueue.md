defined in header `"igraphics_queue.hpp"`

`class IGraphicsQueue;`

IGraphicsQueue is an interface to the queue used by the GPU to render to the attached surface.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[getNextFrameIndex\|IGraphicsQueue/getNextFrameIndex]] | get the index of the next frame |
| [[wait\|IGraphicsQueue/wait]] | wait until all enqueued commands have completed |
| [[present\|IGraphicsQueue/present]] | present the current framebuffer |
| [[submitCommands\|IGraphicsQueue/submitCommands]] | submit commands to the graphics queue and execute them |