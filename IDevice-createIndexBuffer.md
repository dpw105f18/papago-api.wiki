## Methods
| Method  | Input | Description
| ------------- | ------------- |------------- |
| unique_ptr\<IBufferResource\> createIndexBuffer\<uint32_t\> | vector\<uint32_t\> index_data | index_data is a vector which must consist of uint32 data type. Vertex_data data is turned into a buffer resource and then uploaded to the GPU.

## EXAMPLE
unique_ptr\<IBufferResource\> createIndexBuffer\<uint32_t\>(vector\<uint32_t\> index_data)

| Parameter | Description |
| ------------- | ------------- |
| index_data | index_data is a vector which must consist of uint32 data type. Vertex_data data is turned into a buffer resource and then uploaded to the GPU. |

