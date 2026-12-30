Synchronization2
================

The device enables ``VkPhysicalDeviceSynchronization2Features``. The renderer
uses ``vkCmdPipelineBarrier2`` for barriers and ``vkQueueSubmit2`` for queue
submission.

``VkDependencyInfo`` groups memory, buffer, and image barriers. Each barrier
carries its own source/destination stages and access masks, rather than
sharing the legacy call's stage masks. Submission uses ``VkSubmitInfo2``
with command-buffer and semaphore information.

The device's ``QueueSemaphoreWait`` associates a semaphore with the stage at
which the submitted work consumes its result. The render graph uses this for
image acquisition and transfer uploads.

Synchronization2 makes dependencies more explicit; it does not infer them.
Keep barrier scopes consistent with actual resource usage and pair release
and acquire operations when transferring queue-family ownership.
See :doc:`synchronization-B` and :doc:`queues`.
