```c++
class object {
	mat4 depthMVP;
	mat4 MVP;
	mat4 depthBiasMVP;
    vector<vec3> positions;
    vector<vec3> colors;
	vector<int> indices;
}

std::vector<Object> objects = {
    // Initializer list of objects to draw
};
auto actual_surface = /*get from GLFW or other...*/
Surface surface = Surface(actual_surface);

Device device = Device::enumerateDevices()[0];

VertexShader shadowVertexShader = VertexShader::compileFromFile("shadow.vert"); 
FragmentShader shadowFragmentShader = FragmentShader::compileFromFile("shadow.frag");
RenderPass shadowPass = RenderPass(shadowVertexShader, shadowFragmentShader);

VertexShader vertexShader = VertexShader::compileFromFile("main.vert"); 
FragmentShader fragmentShader = FragmentShader::compileFromFile("main.frag"); 
RenderPass mainPass = RenderPass(vertexShader, fragmentShader); 

SwapChain swapChain = device.createSwapChain(Format::RGBA,3, SwapChain::FIFO_BUFFERING, surface);

ImageResource depthBuffer = device.createImageResource(surface.width(), surface.height(), S32Float, ImageResource::IMAGE_DEPTH_BUFFER);
ImageResource shadowDepthBuffer = device.createImageResource(1024, 1024, API::S32Float, ImageResource::IMAGE_DEPTH_BUFFER);
GraphicsQueue graphicsQueue = device.createGraphicsQueue(swapChain); 

Sampler2D sampler = Sampler2D();
sampler.SetMagFilter(Sampler::NEAREST);
sampler.SetMinFilter(Sampler::NEAREST);
sampler.SetTextureWrapS(Sampler::CLAMP_TO_EDGE);
sampler.SetTextureWrapT(Sampler::CLAMP_TO_EDGE);

CommandBuffer cBuf1 = device.createCommandBuffer(CommandBuffer::AUTOMATIC_RESET);
cBuf1.begin(shadowPass);
cBuf1.setPrimitiveTopology(Topology::TRIANGLES);
cBuf1.setDepthBuffer(shadowDepthBuffer);
cBuf1.clearDepthBuffer();
cBuf1.setDepthTest(DepthTest::DEPTH_LESS);

SubCommandBuffer sBuf1 = device.createSubCommandBuffer(SubCommandBuffer::REUSE);
sBuf1.begin(shadowPass);
for(Object& obj : objects){
	BufferResource dmvpRes = device.createBufferResource();
	dmvpRes.upload(obj.depthMVP);
    sBuf1.setUniform("depthMVP", dmvpRes);
	
	//obj.depthMVP = /*...*/; //<-- does not affect resource!
	
	
    sBuf1.setInput("position", device.createBufferResource().upload(obj.position));
    sBuf1.setIndexBuffer(device.createBufferResource().upload(obj.indices)); 
    sBuf1.drawInstanced(obj.indices.size(), 1, 0, 0);
}
sBuf1.end();

cBuf1.executeSubCommands({sBuf1});
cBuf1.end();

CommandBuffer cBuf2 = device.createCommandBuffer(CommandBuffer::REUSE);
cBuf2.begin(mainPass);
cBuf2.setPrimitiveTopology(Topology::TRIANGLES);
cBuf2.setOutput("outColor", swapchain);
cBuf2.setDepthBuffer(depthBuffer);
cBuf2.clearFrameBuffer(0.0f, 0.0f, 0.0f, 1.0f);
cBuf2.clearDepthBuffer(1.0f);
cBuf2.setDepthTest(DepthTest::DEPTH_LESS);
cBuf2.setUniform("shadowMap", shadowDepthBuffer, sampler);	//<-- shows dependency with shadowPass

SubCommandBuffer sBuf2 = device.createSubCommandBuffer(SubCommandBuffer::REUSE);
sBuf2.begin(mainPass);
for(auto& obj : objects){	
    sBuf2.setUniform("MVP", device.createBufferResource().upload(obj.MVP));
    sBuf2.setUniform("depthBiasMVP", device.createBufferResource().upload(obj.depthBiasMVP));
    sBuf2.setInput("position", device.createBufferResource().upload(obj.positions));
    sBuf2.setInput("color", device.createBufferResource().upload(obj.colors));
	
	//sBuf2.setInterleavedInput({"position", "uv", "norm"}, vertexbufferResource);
	
    sBuf2.setIndexBuffer(device.createBufferResource().upload(obj.indices));
    sBuf2.drawInstanced(obj.indices.size(), 1, 0, 0);
}
sBuf2.end();

cBuf2.executeSubCommands(sBuf2);
cBuf2.end();

while(true){	
	graphicsQueue.submitCommands({cBuf1, cBuf2});
	swapChain.present();
}
```
