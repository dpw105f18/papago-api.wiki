## Download entire dynamic buffer
```c++
template<typename T> std::vector<T> download()
```
Copies the data from the entire buffer into a vector and returns the vector.

### Return
A std::vector filled with the data from the buffer formatted as type T

## Download sub resource from dynamic buffer at index
```c++
template<typename T> T download(size_t index);
```
Copies the data from an element of the buffer onto the CPU and returns it

### Return
Element at index formatted as type T