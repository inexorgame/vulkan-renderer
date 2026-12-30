Vulkan Synchronization: Fences and Semaphores
=============================================

Fences tell the CPU when a submitted batch has completed. Binary semaphores
order GPU submissions and presentation. They solve different problems and
are not interchangeable.

Frame Slots
-----------

:cpp:class:`inexor::vulkan_renderer::render_graph::FrameSyncManager` tracks the
submission fence for each frame slot. Before reusing a slot, the graph waits
for its prior submission. This protects mapped buffers, descriptor sets,
command buffers, and other per-frame allocations from premature reuse.

A frame-slot index is not a swapchain-image index. The swapchain can expose a
different number of images, and acquisition decides which image is available.
Do not index frame-local resources with an acquired image index.

Submission and Presentation
---------------------------

* Image-available semaphores gate use of acquired swapchain images.
  The graphics wait uses the color-attachment-output stage.
* A separate upload submission signals an upload-finished semaphore; graphics
  waits at the relevant consumer stage.
* Graphics signals rendering-finished semaphores for presentation.
* The graphics submission fence is registered for the frame slot and resource
  ownership tracking.

Deferred releases wait for all fences associated with a resource before
destroying it. C++ object lifetime alone cannot establish GPU completion.
Avoid adding ``vkDeviceWaitIdle`` to every frame; use the existing frame-slot
and deferred-release mechanisms.

See :doc:`swapchain`, :doc:`synchronization-B`, and :doc:`synchronization-C`.
