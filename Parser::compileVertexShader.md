## Compile Vertex Shader from string
```C++
std::unique_ptr<IVertexShader> compileVertexShader(
  const std::string& source, 
  const std::string& entryPoint)
```
This function takes in the source code for a vertex shader in GLSL and compiles it into SPIR-V bytecode, while also reading the input and bindings and includes them in the [[IVertexShader]] object, which is later used by the [[IRenderPass]].

### Returns 
Returns unique pointer to an [[IVertexShader]] Object

### Parameters
| Parameter     | Description   |
| ------------- | ------------- |
| source        | the vertex shaders source code in GLSL |
| entryPoint    | entry function name in the vertex shader program |
