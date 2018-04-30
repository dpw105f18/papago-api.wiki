## Methods
| Method  | Input | Description
| ------------- | ------------- |------------- |
| unique_ptr\<IShaderProgram\> createShaderProgram| IVertexShader &vertexShader, IFragmentShader &fragmentShader | vertexShader and fragmentShader are shader programs contained in byte format, they are used to create a full shaderprogram that is to be used in a renderpass.

## EXAMPLE
unique_ptr\<IShaderProgram\> createShaderProgram (IVertexShader &vertexShader, IFragmentShader &fragmentShader)

| Parameter | Description |
| ------------- | ------------- |
| vertexShader | vertexShader is a shader program contained in byte format, its used to create a full shaderprogram that is to be used in a renderpass. |
| fragmentShader | fragmentShader is a shader program contained in byte format, its used used to create a full shaderprogram that is to be used in a renderpass. |

