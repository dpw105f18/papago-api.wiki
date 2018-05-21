defined in header `"icommand_buffer.hpp"`

`class ICommandbuffer;`

Objects of this class are used to set a render target and record GPU commands into a [[IRecordingCommandBuffer]] object.
This is the only way to record commands into a [[IRecordingCommandBuffer]].

An instance of this class can be created from the [[IDevice]] method [[createCommandBuffer|IDevice::createCommandBuffer]].

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[record\|ICommandBuffer::record]] | Records commands into a [[IRecordingCommandBuffer]]|