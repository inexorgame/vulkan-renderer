Vulkan Memory Allocator (VMA)
=============================

Vulkan Memory Allocator (VMA) handles allocation and binding of memory for
buffers and images. The device wrapper owns the ``VmaAllocator`` and destroys
it before destroying the Vulkan device.

Resource Strategies
--------------------

Graph buffers distinguish device-local storage from per-frame host-visible
storage. Device-local uploads use staging memory and transfer commands;
frequently rewritten data such as ImGui vertices and camera uniforms can use
per-frame mapped allocations.

Mapped memory is not automatically safe to overwrite. The graph waits for
the frame-slot fence before reusing that slot's data, and handles required
flushes in the buffer upload path. Images use VMA allocations through the
image wrapper; see :doc:`textures`.

Lifetime and Diagnostics
-------------------------

VMA does not know when submitted commands have stopped using an allocation.
The graph's deferred-release mechanism supplies that lifetime guarantee.
Keep the device/allocator alive until all dependent resources are released.

Use ``--debug-vma`` to enable allocator statistics and related debug controls.
``Device::log_vma_statistics()`` reports allocation/block counts and bytes.
JSON dump export is not currently wired into the application; see
:doc:`../debugging/vma-dumps`.
