defined in header `"iimagerresource.hpp"`

`class IImageResource;`

IImageResource is an interface to image data that is located in the GPU.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[upload\|IImageResource::upload]] | uploads data to the image |
| [[download\|IImageResource::download]] | downloads the data from the GPU|
| [[inUse\|IImageResource::inUse]] | tells if a buffer is currently being used by the GPU |
| [[getFormat\|IImageResource::getFormat]] | tells the format of the image resource |
