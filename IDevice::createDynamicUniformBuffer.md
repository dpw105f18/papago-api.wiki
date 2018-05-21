## Create a dynamic uniform buffer
```c++
unique_ptr<IDynamicBufferResource> createDynamicUniformBuffer(size_t object_size, int object_count)
```
### Returns
Returns a unique pointer to an [[IDynamicBufferResource]] containing a dynamic uniform buffer

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| object_size | specifies the size in bytes of each object to be uploaded|
| object_count |specifies the number of objects, which the buffer can contain |


