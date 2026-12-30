Queue Selection and Uploads
===========================

:cpp:struct:`inexor::vulkan_renderer::tools::QueueFamilyIndexCandidates`
records candidate graphics, compute, transfer, and sparse-binding families
and the corresponding queue-create information. Selection is implemented by
``determine_queue_family_indices()`` and tested using synthetic queue properties.

The device exposes graphics and transfer submission paths. The presence of a
compute-family candidate does not mean the graph provides general compute
passes. Presentation support must also be checked against the actual surface.

Uploads may use a dedicated transfer family when suitable. The graph keeps
graphics-only attachment preparation on a graphics-capable queue. When
exclusive resources cross families, a semaphore plus matching release/acquire
barriers establishes the handoff; see :doc:`synchronization-B`.

Do not assume that separate families always exist or that extra queues always
improve performance. Keep the graphics-queue fallback correct and measure
the target hardware.
