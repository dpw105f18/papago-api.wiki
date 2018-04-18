```c++
struct vec3
{
	float x, y, z;
};

class object {
	mat4 depthMVP;
	mat4 MVP;
	mat4 depthBiasMVP;
    vector<vec3> positions;
    vector<vec3> colors;
    vector<int> indices;
}

int main()
{
    auto parser = Parser("[Path to VulkanSDK]/1.0.65.0/Bin32/glslandValidator.exe");
    
    size_t winWidth = 1280;
    size_t winHeight = 800;
    HWND hwnd = StartWindow(winWidth, winHeight);
    Surface surface = Surface(winWidth, winHeight, hwnd);
    
    PhysicalDeviceFeatures features = {};
    features.setSamplerAnisotropy(true);
    std::Vector<Device> devices = Device::enumerateDevices(surface, features, {VK_KHR_SWAPCHAIN_EXTENSION_NAME, VK_KHR_SAMPLER_MIRROR_CLAMP_TO_EDGE_EXTENSION_NAME });
   Device& device = devices[0];
   SwapChain swapChain = device.createSwapChain(Format::eR8G8B8Unorm, 3, SwapChainPresentMode::eMailbox);
 
   VertexShader shadowVertexShader = parser.compileVertexShader("shader/shadow.vert", "main");
   FragmentShader shadowFragmentShader = parser.compileFragmentShader("shader/shadow.frag", "main");
   ShaderProgram shadowProgram = device.createShaderProgram(shadowVertexShader, shadowFragmentShader);
   RenderPass shadowPass = device.createRenderPass(shadowProgram, swapChain);
   shadowPass.setTopology(Topology::eTriangle);


   VertexShader mainVertexShader = parser.compileVertexShader("shader/main.vert", "main");
   FragmentShader mainFragmenetShader = parser.compileVertexShader("shader/main.frag", "main");
   ShaderProgram mainProgram = device.createShaderProgram(mainVertexShader, mainFragmentShader);
   RenderPass mainPass = device.createRenderPass(mainProgram, swapChain);
   mainPass.setTopology(Topology::eTriangle);

   ImageResource depthBuffer = device.createDepthBuffer(...);
   ImageResource shadowDepthBuffer = device.createDepthBuffer(...);
   GraphicsQueue graphicsQueue = device.createGraphicsQueue(swapChain);
   Sampler sampler = device.CreateTextureSampler2D(Filter::eLinear, Filter::eLinear, TextureWrapMode::eMirrorClampToEdge, TextureWrapMode::eMirrorClampToEdge);

   CommandBuffer cBuf1 = device.createCommandBuffer(Usage::eReset);
   cBuf1.begin(shadowPass);
   cBuf1.setDepthBuffer(shadowDepthBuffer);
   cBuf1.clearDepthBuffer(1);
   cBuf1.setDepthTest(DepthTest::eDepthLess);

   SubCommandBuffer sBuf1 = device.createSubCommandBuffer(SubCommandBuffer::eReuse);
   sBuf1.begin(shadowPass);
   for(Object& obj : objects)
   {
     BufferResource dmvpRes = device.CreateBufferResource();
     dmvpRes.upload(obj.depthMVP);
 
     sBuf1.setUniform("depthMVP", dmvpRes);
     sBuf1.setInput(...);
     sBuf1.setIndexBuffer(indexBuffer);
     sBuf1.drawIndexed(obj.indicies.size());
   }
   sBuf1.end();
   cBuf1.executeSubCommands({sBuf1]);
   cBuf1.end();

   CommandBuffer cBuf2 = device.createCommandBuffer(Usage::eReuse);
   cBuf2.begin(mainPass);
   cBuf2.setOutput(...);
   cBuf2.setDepthBuffer(depthBuffer);
   cBuf2.clearFrameBuffer(0.5f, 0.7f, 0.3,f 1.0f);
   cBuf2.clearDepthBufer(1.0f);
   cBuf2.setDepthTest(DepthTest::eDepthLess);
   cBuf2.setUniform("shadowMap", shadowDepthBuffer);

   SubCommandBuffer sBuf2 = device.createSubCommandBuffer(SubCommandBuffer::eReuse)
   sBuf2.begin(mainPass);
   for(auto& obj : objects ) 
   {
      sBuf2.setUniform("MVP", );
      sBuf2.setUniform("depthBiasMVP", );
      sBuf2.setInput("position", );
      sBuf2.setInput("color", );

      sBuf2.setIndexBuffer(...,...);
      sBuf2.drawInstanced(obj.indicies.size(), 1, 0, 0);
   }
sBuf2.end();

cBuf2.executeSubCommands(sBuf2);
cBuf2.end();

std::vector<CommandBuffer> commandBuffers
commandBuffers.push_back(std::move(cBuf1));
commandBuffers.push_back(std::move(cBuf2));

while(true)
{
   graphicsQueue.present(commandBuffers);
}

```