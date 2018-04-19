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
    
    Features features = {};
    features.setSamplerAnisotropy = true;
    std::Vector<Device> devices = Device::enumerateDevices(surface, features, {VK_KHR_SWAPCHAIN_EXTENSION_NAME, VK_KHR_SAMPLER_MIRROR_CLAMP_TO_EDGE_EXTENSION_NAME });
   Device& device = devices[0];
 
   VertexShader shadowVertexShader = parser.compileVertexShader("shader/shadow.vert", "main");
   FragmentShader shadowFragmentShader = parser.compileFragmentShader("shader/shadow.frag", "main");
   
   ShaderProgram shadowProgram = device.createShaderProgram(shadowVertexShader, shadowFragmentShader);
   ImageResource shadowTarget = device.createTexture2D(winWidth, winHeight, Format::eR8G8B8A8Unorm);
   RenderPass shadowPass = device.createRenderPass(shadowProgram, width, height, format, false);

   
   SwapChain swapChain = device.createSwapChain(Format::eR8G8B8Unorm, 3, SwapChainPresentMode::eMailbox);
   GraphicsQueue = device.createGraphicsQueue(swapChain);
   
   VertexShader mainVertexShader = parser.compileVertexShader("shader/main.vert", "main");
   FragmentShader mainFragmenetShader = parser.compileVertexShader("shader/main.frag", "main");
   
   ShaderProgram mainProgram = device.createShaderProgram(mainVertexShader, mainFragmentShader);
   RenderPass mainPass = device.createRenderPass(mainProgram, width, height, format, false);

   ImageResource depthBuffer = device.createImageResource(surface.width(), surface.height(), S32Float, ImageResource::IMAGE_DEPTH_BUFFER);
   ImageResource shadowDepthBuffer = device.createImageResource(1024, 1024, API::S32Float, ImageResource::IMAGE_DEPTH_BUFFER);
   GraphicsQueue graphicsQueue = device.createGraphicsQueue(swapChain);
   Sampler sampler = device.CreateTextureSampler2D(Filter::eLinear, Filter::eLinear, TextureWrapMode::eMirrorClampToEdge, TextureWrapMode::eMirrorClampToEdge);

while(true)
{
	CommandBuffer cmd = device.createCommandBuffer(Usage:eReset);
	cmd.begin(shadowPass, shadowTarget);
	
	//TODO: use shadowDepthBuffer 
	cmd.setInput(vertexBuffer);
	cmd.setIndexBuffer(indicies);
	cmd.drawIndexed(indicies.size());
	
	cmd.end();
	
	CommandBuffer mainCmd = device.createCommandBuffer(Usage:eReuse);
	mainCmd.begin(mainPass, swapChain, graphicsQueue.getCurrentFrameIndex());
	
	std::vector<CommandBuffer> commandBuffers;
	cmds.push_back(std::move(cmd));
	cmds.push_back(std::move(mainCmd));
	
    graphicsQueue.submitCommands(commandBuffers);
	graphicsQueue.present();
	graphicsQueue.wait();


```