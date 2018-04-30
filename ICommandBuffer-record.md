## EXAMPLES
void record(IRenderPass&, ISwapchain&, size_t frameIndex, std::function<void(IRecordingCommandBuffer&)>) <br><br>
void record(IRenderPass&, IImageResource&, std::function<void(IRecordingCommandBuffer&)>)

| Parameter | Description |
| ------------- | ------------- |
| IRenderPass| which renderpass is intended for the commandbuffer|
| ISwapchain| which swapchain is intended for the commandbuffer |
| frameIndex| which framebuffer in the swapchain is intended for the commandbuffer |
| IImageResource|  |
| std::function<void(IRecordingCommandBuffer&)>| Please see IRecordingCommanderBuffer |
