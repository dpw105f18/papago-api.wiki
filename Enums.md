defined in header `"api_enums.hpp"`

IDynamicBufferResource is an interface to a dynamic buffer in the GPU.
Different from an IBufferResource, this class may contain several sub resources, which can be switched between using commands. 

## Enums
| Format  | Description |
| ------------- | ------------- |
| eR8G8B8Unorm | Red Green Blue unsigned normalized integers |
| eR8G8B8A8Unorm | Red Green Blue Alpha unsigned normalized integers|
| eB8G8R8A8Unorm | Blue Green Red Alpha unsigned normalized integers|
| eS8Uint| unsigned integer |
| eD32Sfloat| float |
| eD32SfloatS8Uint| float unsigned integer |
| eD24UnormS8Uint| unsigned normalized integers unsigned integer |

| SamplerD | Description |
| ------------- | ------------- |
| e1D | Indicates a 1-dimensional texture sampler |
| e2D | Indicates a 2-dimensional texture sampler |
| e3D | Indicates a 3-dimensional texture sampler |

| TextureWrapMode | Description |
| ------------- | ------------- |
| eClampToBorder | clamp to border wrap mode |
| eClampToEdge | clamp to edge wrap mode |
| eMirroredRepeat | mirrored repeat wrap mode |
| eMirrorClampToEdge | mirror clamp to edge wrap mode. Only supported if VK_KHR_sampler_mirror_clamp_to_edge extension is enabled |
| eRepeat | repeat wrapmode wrap mode |