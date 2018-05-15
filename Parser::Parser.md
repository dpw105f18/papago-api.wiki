## Initialize Parser
```C++
Parser::Parser(const std::string& compilePath);
```

Creates an instance of the parser class which uses the program that the compilePath references.
The implementation expects an executable like glslvalidator.exe from https://github.com/KhronosGroup/glslang or similar.

Parameter Name | Description
---|---
compilePath | full path to the program which should be used to compile the shaders