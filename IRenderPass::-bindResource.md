This method allows resources to be bound to slots in the [[IShaderProgram]], which are part of the render state, by name alone.

## Binding a regular buffer
```c++
void bindResource(const std::string& name, IBufferResource& buffer)
```

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| name| Name of binding in shader|
|buffer | [[IBufferResource]] to bind to parameter |

## Binding a dynamic buffer
```c++
bindResource(const std::string& name, IDynamicBufferResource& buffer) 
```

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| name | Name of binding in shader|
|buffer | [[IDynamicBufferResource]] to bind to parameter |

## Binding a combined image and sampler
```c++
void bindResource(const std::string& name, IImageResource& image, ISampler& sampler)
```

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| name | Name of binding in shader|
| image | [[IImageResource]] texture to bind |
| sampler | [[ISampler]] used to sample from texture |