defined in header `"iimagerresource.hpp"`

`class IImageResource;`

IImageResource is an interface to image data that is located in the GPU. Objects of this class can be used to represent both on and off screen color and depth buffers.

Creating an instance of this class containing color data is done using the [[createTexture2D|IDevice::createTexture2D]] on [[IDevice]].
For depth data use [[createDepthTexture2D|IDevice::createDepthTexture2D]].

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[upload\|IImageResource::upload]] | uploads data to the image |
| [[download\|IImageResource::download]] | downloads the data from the GPU|
| [[inUse\|IImageResource::inUse]] | tells if a buffer is currently being used by the GPU |
| [[getFormat\|IImageResource::getFormat]] | tells the format of the image resource |
