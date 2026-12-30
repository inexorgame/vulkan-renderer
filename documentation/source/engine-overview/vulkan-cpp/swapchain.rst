Swapchain Management
====================

The :cpp:class:`inexor::vulkan_renderer::wrapper::swapchains::Swapchain`
manages presentation images, image views, acquisition, and presentation
synchronization for a window surface.

The graph's
:cpp:class:`inexor::vulkan_renderer::render_graph::SwapchainManager`
collects the swapchains written by passes, acquires their images, prepares
layout transitions, and presents after rendering.

Frame Slots and Images
----------------------

The acquired image index identifies a presentation image, whereas the frame
slot identifies reusable CPU/GPU frame resources. The swapchain tracks
in-flight image ownership separately. See :doc:`synchronization-A`.

``--vsync`` requests synchronized presentation. The available surface formats,
present modes, and extents are queried from the device/surface; do not assume
that every requested mode or image count is supported.

Resize and Recreation
----------------------

Window resize and out-of-date/suboptimal presentation results can require
recreation. The application updates the swapchain and dependent render
resources; new image views and attachment extents must reach the next frame's
rendering information. Minimized windows cannot be rendered like ordinary
nonzero-size windows.

When diagnosing resize problems, check image/view lifetime, frame fences,
descriptor updates, and cached command invalidation together. Old objects
must not be destroyed while outstanding work still references them.
