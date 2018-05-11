***
ISurface is an interface class for creating surfaces. Please note PapaGo does not come with a standard way of creating windows and is thus the developers responsibility. The examples shown here are for Win32 windows.

## Methods
| Methods  | Description |
| ------------- | ------------- |
| [[getWidth\|ISurface/getWidth]] | Returns the width of the surface |
| [[getHeight\|ISurface/getHeight]] | Returns the height of the surface |
| [[createWin32Surface\|ISurface/createWin32Surface]] | Creates a Window surface alongside with a handle. Despite the name of the method it can be used to make other types of windows than Win32. |

```c++
#include "isurface.hpp"
#include "idevice.hpp"
#include "api_enums.hpp"
#include "iswapchain.hpp"

int main()
{
   auto hwnd = StartWindow(800, 600);
   auto surface = ISurface::createWin32Surface(800, 600, hwnd);

   //surfaceWidth is set to 800
   auto surfaceWidth = surface->getWidth();
   //surfaceHeight is set to 600
   auto surfaceHeight = surface->getHeight();
}

//Non api-related method, only an example of how to create a window.
HWND StartWindow(size_t width, size_t height)
{
	auto hInstance = GetModuleHandle(nullptr);
	auto windowName = L"test window name";
	auto windowClassName = L"testWindowClassName";

	WNDCLASSEX wc = {};
	wc.cbSize = sizeof(WNDCLASSEX);
	wc.style = CS_HREDRAW | CS_VREDRAW;
	wc.lpfnWndProc = wndProc;
	wc.hInstance = hInstance;
	wc.hIcon = LoadIcon(nullptr, IDI_APPLICATION);
	wc.hCursor = LoadCursor(nullptr, IDC_ARROW);
	wc.hbrBackground = reinterpret_cast<HBRUSH>(COLOR_WINDOW + 2);
	wc.lpszClassName = windowClassName;
	wc.hIconSm = LoadIcon(nullptr, IDI_APPLICATION);

	if (!RegisterClassEx(&wc))
	{
		throw std::runtime_error("Could not register window class");
	}

	HWND hwnd;
	try {
		hwnd = CreateWindowEx(0,
			windowClassName,
			windowName,
			WS_OVERLAPPEDWINDOW,
			CW_USEDEFAULT, CW_USEDEFAULT,
			width, height,
			nullptr, nullptr,
			hInstance, nullptr);

		if (!hwnd) throw std::runtime_error("Could not create window");

		ShowWindow(hwnd, true);
		UpdateWindow(hwnd);

		return hwnd;
	}
	catch (const std::runtime_error& e)
	{
		auto errorCode = GetLastError();
		std::cout << "error code: " << errorCode << "\nWhat: " << e.what() << std::endl;
		throw;
	}
	catch (...)
	{
		auto errorCode = GetLastError();
		std::cout << "error code: " << errorCode << "\nWhat: " << "..." << std::endl;
	}
	return nullptr;
}
```