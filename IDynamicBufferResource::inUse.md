## Check if the dynamic buffer is used by the GPU
```c++
bool inUse()
```
Checks whether the buffer is currently in use by the GPU.
This should be called before uploading data to the buffer to make sure not to corrupt the data in the buffer while the GPU is using it.

A buffer is considered 'in use' when it is used in a render pass and that render pass and associated commands are being executed on the GPU.

### Return
true if the resource is currently in use; otherwise, false