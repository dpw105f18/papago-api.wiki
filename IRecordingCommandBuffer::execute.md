## EXAMPLE
```c++
IRecordingCommandBuffer& execute(std::vector<std::unique_ptr<ISubCommandBuffer>>& subCommands)
```

This method is used to record the commands of a collection of ISubCommandBuffers.
The recording order, and thus execution order, of the ISubCommandBuffers is determined by their order in the submitted vector.

| Parameter | Description |
| ------------- | ------------- |
| subCommands| Vector of ISubCommandBuffers |