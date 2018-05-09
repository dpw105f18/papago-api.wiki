`bool inUse()`

Checks whether the buffer is currently in use by the GPU.
This should be called before uploading data to the buffer to make sure not to corrupt the data in the buffer while the GPU is using it.

### Return
true if the resource is currently in use; otherwise, false

Exception Type | Error Code | Description
---|---|---
std::system_error|-1| out of host memory
std::system_error|-2| out of device memory
std::system_error|-4| device lost