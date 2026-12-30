Vulkan Synchronization: Pipeline Barriers and Events
====================================================

Pipeline barriers describe execution and memory dependencies between accesses.
For images they also perform layout transitions. The renderer uses
``VkBufferMemoryBarrier2``, ``VkImageMemoryBarrier2``, and
``vkCmdPipelineBarrier2`` through
:cpp:class:`inexor::vulkan_renderer::wrapper::synchronization::PipelineBarrierBatchBuilder`.

Common Transitions
------------------

* Buffer uploads: transfer writes become visible to the relevant vertex,
  index, or shader reads.
* Texture uploads: the image is prepared for transfer, copied from staging
  memory, then transitioned to its shader-readable layout.
* Attachments: color/depth images are prepared for rendering; acquired
  swapchain images transition between rendering and presentation.

Choose stage and access masks for the actual producer and consumer. Submission
order alone does not make earlier writes visible to later reads.

Queue Ownership
---------------

When an exclusive resource crosses from a dedicated transfer queue family to
the graphics family, the upload records a release barrier. The graphics batch
records a matching acquire barrier and waits on the upload semaphore.
If both operations use the same queue family, no ownership transfer is needed.

Attachment initialization uses graphics-only stages, so the graph routes such
updates through a graphics-capable path instead of a transfer-only queue.
See :doc:`queues` and :doc:`sync2`.

Events
------

Vulkan events can split the producer and consumer sides of a dependency,
but the current render graph does not implement an event-based scheduling API.
Use the existing barrier batching path rather than assuming events are part
of graph compilation.
