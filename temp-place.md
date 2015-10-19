    std::vector<std::pair<IDXGISwapChain*, Window*>> m_SwapChains;

    bool GraphicsDriverDX11::initialize(Window* window)
    {
        /**
         * Initialization follows the steps below:
         *
         *     1. Verify the window
         *     2. Create the device, device context, and swap chain
         *     3. Set the default render states
         */

        bool result = false;
        HWND hwnd = 0;

        if(m_Device == nullptr)
        {
            if(validateWindow(window, hwnd))
            {
                if(createDeviceAndSwapChain(window, hwnd))
                {
                    // set states
                    result = true;
                }
                else
                {
                    OcularLogger->fatal("Failed to create Device and Swap Chain", OCULAR_INTERNAL_LOG("GraphicsDriverDX11", "initialize"));
                }
            }
            else
            {
                OcularLogger->fatal("Failed to initialize Graphics Driver: invalid HWND", OCULAR_INTERNAL_LOG("GraphicsDriverDX11", "initialize"));
            }
        }
        else
        {
            OcularLogger->warning("Graphics Driver already initialized", OCULAR_INTERNAL_LOG("GraphicsDriverDX11", "initialize"));
        }

        return result;
    }

    bool GraphicsDriverDX11::validateWindow(Window* window, HWND& hwnd)
    {
        bool resut = false;

        if(window)
        {
            WindowWin32* window32 = dynamic_cast<WindowWin32*>(window);

            if(window32)
            {
                hwnd = window32->getHWND();

                if(IsWindow(hwnd))
                {
                    result = true;
                }
                else
                {
                    OcularLogger->error("HWND is invalid", OCULAR_INTERNAL_LOG("GraphicsDriverDX11", "validateWindow");
                }
            }
            else
            {
                OcularLogger->error("Invalid window for DirectX application", OCULAR_INTERNAL_LOG("GraphicsDriverDX11", "validateWindow"));
            }
        }
        else
        {
            OcularLogger->error("Window is NULL", OCULAR_INTERNAL_LOG("GraphicsDriverDX11", "validateWindow"));
        }

        return result;
    }

    bool GraphicsDriverDX11::createDeviceAndSwapChain(Window* window, HWND const hwnd)
    {
        bool result = false;

        return result;
    }