Vulkan Synchronization: Timeline Semaphores
===========================================

Timeline semaphores represent monotonically increasing completion values.
They can let multiple submissions wait for specific milestones instead of
managing a separate binary semaphore for each dependency.

Current Implementation
----------------------

The renderer's
:cpp:class:`inexor::vulkan_renderer::wrapper::synchronization::Semaphore`
creates binary semaphores. Frame reuse and deferred destruction are tracked
with fences, and uploads/presentation use binary semaphore waits and signals.
There is no timeline-value scheduler or timeline-semaphore wrapper.
Using ``vkQueueSubmit2`` does not by itself make a semaphore a timeline semaphore.

Requirements for an Extension
-----------------------------

A timeline-based scheduler would need explicit device-feature enablement,
timeline semaphore creation, monotonically increasing signal values, and a
mapping from resource uses to completion values. Host waits and teardown
would need to use that mapping consistently.

Swapchain acquisition and presentation still require their supported binary
semaphore flow; do not replace those semaphores with timeline semaphores.
See :doc:`synchronization-A` for the working implementation.
