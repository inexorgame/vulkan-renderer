Dynamic Rendering
=================

The device enables Vulkan 1.3 dynamic rendering. Instead of creating a
``VkRenderPass`` and framebuffer for every attachment combination, each graph
pass provides attachment information to ``vkCmdBeginRendering`` through
:cpp:class:`inexor::vulkan_renderer::wrapper::commands::CommandBufferBuilder`.

Declaring Attachments
---------------------

Use ``GraphicsPassBuilder::writes_to()`` for color/depth textures and swapchains.
An optional clear value selects clearing; passes such as the ImGui overlay
preserve the preceding color result rather than clearing it again.

The graph caches texture attachment information and refreshes the acquired
swapchain image for each frame. With MSAA, the octree renderer writes a
multisampled color attachment and resolves to the swapchain.

Pipeline Compatibility
----------------------

The pipeline builder records color/depth attachment formats and sample count.
These must match the actual attachments; dynamic rendering does not make
incompatible pipelines valid. The recording callback still binds the pipeline,
descriptors, viewport/scissor, and draw resources explicitly.

Dynamic rendering also does not replace memory synchronization or image
layout transitions. See :doc:`synchronization-B`, :doc:`pipelines`, and
:doc:`../general/rendergraph`.
