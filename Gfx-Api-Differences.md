
# Differences between Vk, D3D & MTL

| GFX Object\API | Vulkan | Direct3D12 | Metal |
|:-:|:-:|:-:|:-:|
|CommandBuffer|Secondary|Bundle|ParallelCommandEncoder|
|PipelineState|Pipeline|PipelineState|PipelineState|
|BindingLayout|PipelineLayout|RootSignature|-|
|BindingGroup|DescriptorSet|DescriptorHeap|-|
|RenderPass|RenderPass|-|RenderPassDesc|
|SwapChain|SwapChain|SwapChain|MTLLayer|
|RenderTarget|Framebuffer & ImageView|Resource & RTV|MTLLayer|
|Barrier|MemoryBarrier|ResourceBarrier|textureBarrier|
|Buffer|Buffer|Resource|MTLBuffer|
|Texture|Image|Resource|MTLTexture|
|BufferView|BufferView|DSV/UAV/SRV/RTV|-|
|TextureView|ImageView|DSV/UAV/SRV/RTV|-|
|MemoryAllocator|||MTLHeap|

# Debug Utility

| API | Vulkan | Direct3D12 | Metal |
|:-:|:-:|:-:|:-:|
|Object Name| DebugMarkerSetObjectName | SetName | label |
|Command| DebugMarkerInsert | PIXSetMarker | insertDebugSignpost |
|| DebugMarkerBegin | PIXBeginEvent | pushDebugGroup |
|| DebugMarkerEnd | PIXEndEvent | popDebugGroup |
