Vulkan Create-Info Helpers
==========================

``inexor::vulkan_renderer::tools::make_info<T>()`` initializes supported Vulkan
structures and sets the appropriate ``sType``. The declarations live in
``tools/make_info.hpp`` and specializations in ``tools/make_info.cpp``.

.. code-block:: cpp

   auto info = inexor::vulkan_renderer::tools::make_info<VkFenceCreateInfo>();
   info.flags = VK_FENCE_CREATE_SIGNALED_BIT;

The helper reduces repetitive initialization; it does not choose every
resource-specific field or validate a ``pNext`` chain. Set required handles,
counts, pointers, and flags explicitly before calling Vulkan.
Only use supported specializations and add a matching specialization when
introducing a new Vulkan structure.

See :doc:`../vulkan-cpp/error-handling` for checking the resulting API call.
