This method allows resources to be bound to slots in the shaders, which are part of the render state, by name alone.

## Method overloads
virtual void bindResource(const std::string& name, IImageResource&, ISampler&) = 0;

### Binding a regular buffer
```c++
void bindResource(const std::string& name, IBufferResource& buffer)
```
| Parameter | Description |
| ------------- | ------------- |
| name| Name of binding in shader|
|buffer | Buffer resource to bind to parameter |

### Binding a dynamic buffer
```c++
bindResource(const std::string& name, IDynamicBufferResource& buffer) 
```
| Parameter | Description |
| ------------- | ------------- |
| name | Name of binding in shader|
|buffer | Buffer resource to bind to parameter |

### Binding a combined image and sampler
```c++
void bindResource(const std::string& name, IImageResource& image, ISampler& sampler)
```
| Parameter | Description |
| ------------- | ------------- |
| name | Name of binding in shader|
| image | Image texture to bind |
| sampler | Sampler used to sample from texture |