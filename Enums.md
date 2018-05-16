defined in header `"api_enums.hpp"`

IDynamicBufferResource is an interface to a dynamic buffer in the GPU.
Different from an IBufferResource, this class may contain several sub resources, which can be switched between using commands. 

## Enums
| Format  | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |
| eR8G8B8A8Unorm | download the data from the buffer |
| eB8G8R8A8Unorm | tells if a buffer is currently being used by the GPU |
| eS8Uint| uploads data to the buffer |
| eD32Sfloat| download the data from the buffer |
| eD32SfloatS8Uint| tells if a buffer is currently being used by the GPU |
| eD24UnormS8Uint| tells if a buffer is currently being used by the GPU |

| TypeEnums | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |

| DepthTest | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |

| ImageType | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |

| SamplerD | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |

| Wrap | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |

| TextureWrapMode | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | uploads data to the buffer |