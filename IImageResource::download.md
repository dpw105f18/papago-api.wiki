`template<typename T> std::vector<T> IImageResource::download();`

Copies the data from the image into a vector and returns the vector.

### Return
A std::vector filled with the data from the buffer formatted in the same format as returned by `IImageResource::getFormat()`

Exception | Error Code | Description
---|---|---
std::system_error|-1|out of host memory
std::system_error|-2|out of device memory