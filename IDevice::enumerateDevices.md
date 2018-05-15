## Search for a GPU on the system.
```c++
static vector<unique_ptr<IDevice>> enumerateDevices(ISurface& surface, const Features& features, const Extensions& extensions);
```

### Returns
Return a vector of unique pointers to IDevices, which has certain features and extensions avaliable.

### Parameters
| Parameter | Description |
| ------------- | ------------- |
| surface | The window surface to draw to |
| features | A collection of GPU features to enable on the device |
| extensions | A collection of GPU extensions to require from the device |