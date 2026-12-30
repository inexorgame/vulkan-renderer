VMA dumps
=========

.. note::
    Read VMA's documentation of this feature `here <https://gpuopen-librariesandsdks.github.io/VulkanMemoryAllocator/html/statistics.html#statistics_json_dump>`__.

.. warning::
    JSON dump export is not wired into the current application. ``--debug-vma``
    enables allocator statistics and debug controls, not a JSON file exporter.
    The device uses ``vmaCalculateStatistics``, not ``vmaBuildStatsString``.

For current diagnostics, start the example with ``--debug-vma`` and inspect
the allocation/block counts and bytes in the log. Compare the same scene
before and after repeated resize/recreation operations. See
:doc:`../vulkan-cpp/vma` for allocation lifetime.

The visualization below illustrates the upstream VMA dump format and an
earlier debugging workflow. To add export, pair ``vmaBuildStatsString`` with
``vmaFreeStatsString`` and report file-write failures explicitly.

- We use `Vulkan Memory Allocator (VMA) <https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator>`__.
- VMA can export an overview of the current GPU memory allocations into a JSON file which can be converted into an image using `VMA's VmaDumpVis tool <https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator/tree/master/tools/GpuMemDumpVis>`__.
- This way we can see which memory pools exist, which memory blocks are allocated, and what they are used for. 
- This is a very simple example of such an image generated from a memory dump with `VMA's VmaDumpVis <https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator/tree/master/tools/GpuMemDumpVis>`__.:

.. figure:: ../../images/vma/vma-1.png
    :width: 600
    :alt: VMA allocation visualization showing occupied regions within GPU memory blocks.

    Example of a VMA memory-block visualization, not current application output.

- In march 2020, a `bug in Inexor's early graphics memory management <https://community.khronos.org/t/texture-corruption-when-window-is-resized/105456>`__ caused textures to corrupt on window resize.
- VmaDumpVis helped to resolve the issue by proving the memory consumption increased after each resize, which means the texture memory was simply not freed when the swapchain was recreated.
- This is an example of how VMA and VmaDumpVis make debugging graphics memory easier.
