## Record subcommand buffers for execution
```c++
IRecordingCommandBuffer& execute(const vector<reference_wrapper<ISubCommandBuffer>>& subCommands)
```

This method is used to record the commands of a collection of [[ISubCommandBuffers|ISubCommandBuffer]].
The recording order, and thus execution order, of the [[ISubCommandBuffers|ISubCommandBuffer]] is determined by their order in the submitted vector.

### Returns
Returns a reference to the [[IRecordingCommandBuffer|IRecordingCommandBuffer]], which the method was called on.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| subCommands| Vector of [[ISubCommandBuffer]] references |