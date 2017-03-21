## Direct3D 11 Multisampling

Almost shamefully, after all this time Ocular still does not have multisampling support. It was always something pushed to the side as more important tasks kept popping up. But now that I am back after a several month hiatus, I am in need of a relatively simple exercise to get back into the swing of things. 

In this article, we will go over the two main approaches to implementing hardware MSAA in Direct3D 11 and why one method was chosen over the other for use in Ocular. 

## What is Multisampling?

Multisampling is a form of anti-aliasing, and is also known as MSAA (**M**ulti**s**ampling **a**nti-**a**liasing). 

A great general overview of multisampling [may be found here](https://mynameismjp.wordpress.com/2012/10/24/msaa-overview/).

In Direct3D 11, one may either manually implement multisampling (or any other anti-aliasing strategy) in shaders or they can take advantage of hardware MSAA provided by Direct3D. This section (and article as a whole) will cover how to implement the latter.

### Creating a Multisampled Texture

Enabling multisampling is quite simple and is done inside of the [`D3D11_TEXTURE2D_DESC`](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476253(v=vs.85).aspx).

Whenever we wish to create a multisampled texture, we set the appropriate [`SampleDesc`](https://msdn.microsoft.com/en-us/library/windows/desktop/bb173072(v=vs.85).aspx) values. `SampleDesc` itself is broken into two components: `Count` and `Quality`. 

`Count` specifies the number of samples to take and must always be some power of two. 

`Quality` refers to the image quality level and lies on the range `[0, CountQualityLevel - 1]`, where higher the quality the lower the performance.

A sample texture description with multisampling enabled looks like the following:

        D3D11_TEXTURE2D_DESC textureDescr;
        ZeroMemory(&textureDescr, sizeof(D3D11_TEXTURE2D_DESC));

        textureDescr.Width              = TextureWidth;
        textureDescr.Height             = TextureHeight;
        textureDescr.MipLevels          = 1;
        textureDescr.ArraySize          = 1;
        textureDescr.Format             = DXGI_FORMAT_R8G8B8A8_UNORM;
        textureDescr.Usage              = D3D11_USAGE_DEFAULT;
        textureDescr.BindFlags          = D3D11_BIND_RENDER_TARGET;
        textureDescr.SampleDesc.Count   = MultisampleCount;
        textureDescr.SampleDesc.Quality = MultisampleQuality - 1;
        textureDescr.CPUAccessFlags     = 0

Note the following restrictions:

* `Dimensions` may be limited based on the multisampling approach.
* `Format` may be limited based on the multisampling approach.
* `CPUAccessFlags` must be set to zero (none) for multisampled resources.

### Calculating Multisample Count and Quality

A sample count of `1` with a quality of `0` indicates no multisampling.

To enable multisampling, the sample count must be set to some power of two on the range `[2, D3D11_MAX_MULTISAMPLE_SAMPLE_COUNT]`. The true maximum count is implementation dependent, and so should be verified at runtime. This is done within Ocular using the following method:

    ...

### Creating Multisampled Views

In order to make use of our multisampled resources, we must also use multisampled views. In fact, 

> If multi-sample antialiasing is being used, all bound render targets and depth buffers must have the same sample counts and quality levels. ([Source](https://msdn.microsoft.com/en-us/library/windows/desktop/bb173072(v=vs.85).aspx))

So not only must we have a multisampled render buffer, but also multisampled render target view, depth-stencil buffer, and depth-stencil view. Fortunately making a multisampled view requires only modifying the [`ViewDimension`](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476206(v=vs.85).aspx) property of the descriptor. 

For example, creating a multisampled render-target view can be as simple as:

    CD3D11_RENDER_TARGET_VIEW_DESC rtvDescr(D3D11_RTV_DIMENSION_TEXTURE2DMS);

### Summary

In general, the following is required to make use of hardware MSAA (irregardless of approach) in Direct3D 11:

* Multisampled render target resource.
* Multisampled render target view.
* Multisampled depth-stencil resource.
* Multisampled depth-stencil view.

## ResolveSubresource (Approach A)

This first approach, referred to as Approach A, revolves around the [`ID3D11DeviceContext::ResolveSubresource`](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476474(v=vs.85).aspx) method.

### What is ResolveSubresource

`ResolveSubresource` simply copies a multisampled resource into a non-multisampled resource. In practice, our non-multisampled resource is the swapchain backbuffer and the multisampled resource is some arbitrary texture that we have been rendering to.

There are a few restrictions to using `ResolveSubresource`:

* Both resources must have identical dimensions.
* Both resources must have compatible formats.

The first restriction is self-explanatory, but how compatible must the formats be?

1. If both source and destination resource formats are typed, they must be identical.
2. If one resource is typed and the other is typeless, then the channel components must be identical.
3. If both resources are typeless, they must be identical.

In either situation, a typed format must be provided as the fifth parameter to `ResolveSubresource`. An example of each is shown below:

**(1)** 

* Source: `DXGI_FORMAT_R32G32B32_FLOAT` 
* Destination: `DXGI_FORMAT_R32G32B32_FLOAT` 
* Parameter: `DXGI_FORMAT_R32G32B32_FLOAT`

**(2)**

* Source: `DXGI_FORMAT_R8G8B8A8_TYPELESS`
* Destination: `DXGI_FORMAT_R8G8B8A8_UNORM`
* Parameter: `DXGI_FORMAT_R8G8B8A8_UNORM`

**(3)**

* Source: `DXGI_FORMAT_R16G16B16A16_TYPELESS`
* Destination: `DXGI_FORMAT_R16G16B16A16_TYPELESS`
* Parameter: `DXGI_FORMAT_R16G16B16A16_FLOAT`

### Using ResolveSubresource

So, how do we use this to implement multisampling? 

As you are sure to remember, your modern flip-model swap chain [does not support anti-aliasing](https://msdn.microsoft.com/en-us/library/windows/desktop/hh706346(v=vs.85).aspx#Using_Flip_Model). This means we must render our lovely multisampled scene to a separate render target, and then resolve it to the swap chain backbuffer. 

This second render target has the following restrictions:

* Must have identical dimensions to the backbuffer. 
* Must be a form of one of the following formats: `DXGI_FORMAT_R16G16B16A16_`, `DXGI_FORMAT_B8G8R8A8_`, `DXGI_FORMAT_R8G8B8A8_`

The pseudo-code below shows the general idea of how to make use of `ResolveSubresource`. Specific implementation details of course varies between applications.

    main()
    {
        InitializeD3D11();

        while(KeepRunning())
        {
            ClearBuffers();

            Render();

            SwapBuffers();
        }

        ShutdownD3D11();
    }

    InitializeD3D11()
    {
        CreateDeviceAndContext();
        CreateSwapChain();
        CreateOffscreenBuffers();

        m_D3DDeviceContext->OMSetRenderTargets(1, &m_OffscreenRTV, &m_OffscreenDSV);
    }

    CreateSwapChain()
    {
        DXGI_SWAP_CHAIN_DESC1 descr;
        ZeroMemory(&descr, sizeof(DXGI_SWAP_CHAIN_DESC1));

        descr.Width              = 0;                                 // Value of 0 uses the width of the output window
        descr.Height             = 0;                                 // Value of 0 uses the height of the output window
        descr.Format             = DXGI_FORMAT_R8G8B8A8_UNORM;        // One of the three supported formats for our swap model
        descr.SampleDesc.Count   = 1;                                 // No multisampling on the swapchain buffer
        descr.SampleDesc.Quality = 0;                                 // No multisampling on the swapchain buffer
        descr.BufferUsage        = DXGI_USAGE_RENDER_TARGET_OUTPUT;   // We are rendering to the swapchain buffer
        descr.BufferCount        = 2;                                 // One front, one back buffer
        descr.Scaling            = DXGI_SCALING_STRETCH;              // Use default stretching behavior 
        descr.SwapEffect         = DXGI_SWAP_EFFECT_FLIP_SEQUENTIAL;  // Use the more efficient flip model

        m_DXGIFactory->CreateSwapChainForHwnd(
            m_D3DDevice,
            m_HWND,
            &descr,
            nullptr,
            nullptr,
            &m_D3DSwapChain
        );

        m_D3DSwapChain->GetBuffer(0, IID_ID3D11Texture2D, (void**)&m_SwapChainBuffer);
    }

    CreateOffscreenBuffers()
    {
        // Create the Render Target View 

        D3D11_TEXTURE2D_DESC descr;
        m_SwapChainBuffer->GetDesc(&descr);

        descr.SampleDesc.Count = m_MultiSampleCount;
        descr.SampleDesc.Count = m_MultiSampleQuality;

        m_D3DDevice->CreateTexture2D(&descr, nullptr, m_OffscreenBuffer);

        CD3D11_RENDER_TARGET_VIEW_DESC rtvDescr(D3D11_RTV_DIMENSION_TEXTURE2DMS);

        m_D3DDevice->CreateRenderTargetView(m_OffscreenBuffer, &rtvDescr, m_OffscreenRenderTarget);

        // Create the Depth-Stencil View 

        // ...
    }

    SwapBuffers()
    {
        static const auto ResourceIndex{ D3D11CalcSubresource(0, 0, 1) };

        m_D3DDeviceContext->ResolveSubresource(
            m_SwapChainBuffer, 
            ResourceIndex,
            m_OffscreenBuffer,
            ResourceIndex,
            DXGI_FORMAT_R8G8B8A8_UNORM);

        m_D3DSwapChain->Present(1, 0);
    }

The above can be summarized as:

1. Create the Device, Context, etc. as normal.
2. Create a non-multisampled swap chain with `DXGI_SWAP_EFFECT_FLIP_` and a supported format.
3. Create a multisampled secondary render target and bind it.
4. Clear bound buffers.
5. Render to the secondary render target.
6. Resolve the secondary render target into the backbuffer and present.
7. Return to (4).

## Screen-Space Quad (Approach B) 

Using `ResolveSubresource` is acceptable if you are content with using one of three families of DXGI formats for all of your render textures. In fact, there are real world renderers that I have worked on which have had a very specific set of requirements and `ResolveSubresource` worked perfectly.

But if you want to use alternate formats or different render target dimensions then we require a different approach.

## Enabling in Real Time 




