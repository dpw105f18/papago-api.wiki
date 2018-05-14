## Search for a GPU on the system.
```c++
static vector<unique_ptr<IDevice>> enumerateDevices(ISurface& surface, const Features& features, const Extensions& extensions);
```

This method is used to return a collection of GPU devices on the system, which has certain features and extensions avaliable.

| Parameter | Description |
| ------------- | ------------- |
| surface | The window surface to draw to |
| features | A collection of GPU features to enable on the device |
| extensions | A collection of GPU extensions to require from the device |