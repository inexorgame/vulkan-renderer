Dependency Injection
====================

Dependencies are passed explicitly through constructors rather than retrieved
from a global service locator. For example, Vulkan wrappers receive a device
reference, the render graph receives a device, and render modules receive a
shared graph.

Ownership Is Part of the Interface
----------------------------------

* A reference expresses a required dependency without ownership; its owner
  must outlive the dependent object.
* ``std::unique_ptr`` expresses exclusive ownership.
* ``std::shared_ptr`` extends shared lifetime.
* ``std::weak_ptr`` observes a shared resource without keeping it alive;
  lock it and check the result before use.

The octree renderer receives the graph, swapchain, depth texture, and camera.
This makes its required resources visible without constructing them internally.
Callbacks registered with the graph also depend on captured state, so their
lifetime must be considered during teardown.

There is no dependency-injection container. Follow the constructor and callback
patterns in :doc:`../general/rendergraph` and :doc:`design-patterns`.
