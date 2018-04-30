## Methods
| Method  | Input | Description
| ------------- | ------------- |------------- |
| unique_ptr\<ISwapchain\> createSwapChain | Format format, <br/><br/> size_t framebufferCount, <br/><br/> PresentMode prefferedPresentMode | format specifies in which format the framebuffers in the swapchain will be contained. <br/> framebufferCount specifies how many framebuffers the swapchain will contain. <br/> preferredPresentMode is an Enum which specifies the PresentMode to be used.

## EXAMPLE
unique_ptr\<ISwapchain\> createSwapChain(Format format, size_t framebufferCount, PresentMode prefferedPresentMode)

| Parameter | Description |
| ------------- | ------------- |
| format               | specifies in which format the framebuffers in the swapchain will be contained.|
| framebufferCount     | specifies how many framebuffers the swapchain will contain.|
| preferredPresentMode | is an Enum which specifies the PresentMode to be used.|
