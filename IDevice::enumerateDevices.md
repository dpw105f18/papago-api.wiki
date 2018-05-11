## EXAMPLE
static std::vector<std::unique_ptr<IDevice>> enumerateDevices(ISurface& surface, const Features& features, const Extensions& extensions);

| Parameter | Description |
| ------------- | ------------- |
| surface | The window surface to draw to |
| features | A list of GPU features to enable on the device |
| extensions | A list of GPU extensions to require from the device |