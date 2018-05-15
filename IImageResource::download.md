## Download image resource

```c++
vector<char> IImageResource::download();
```

### Return
A vector filled with the data from the buffer formatted as chars.


### Exceptions
Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory