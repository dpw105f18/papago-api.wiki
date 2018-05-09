## EXAMPLE
unique_ptr\<IBufferResource\> createUniformBuffer(size_t size)

| Parameter | Description |
| ------------- | ------------- |
| size | specifies how much space the uniformBuffer will take |

Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory


