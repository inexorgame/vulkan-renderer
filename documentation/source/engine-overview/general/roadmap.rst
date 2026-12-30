Implementation Status and Extension Points
==========================================

This page describes the checked-in implementation, not a delivery schedule.
Discuss proposed work in the
`issue tracker <https://github.com/inexorgame/vulkan-renderer/issues>`__
before treating it as an agreed project commitment.

Available
---------

* Octree geometry, collision queries, and NXOC serialization.
* Vulkan dynamic rendering, per-frame resources, and graphics/transfer uploads.
* Pass recording with Taskflow and optional secondary-command-buffer caching.
* ImGui overlay, camera/input handling, and CPU/GPU performance measurements.

Not Yet Implemented
-------------------

* Automatic render-graph pass sorting and cycle detection:
  see :doc:`rendergraph`.
* Bindless descriptors: see :doc:`../vulkan-cpp/bindless-rendering`.
* Timeline-semaphore scheduling: see :doc:`../vulkan-cpp/synchronization-C`.
* glTF loading/rendering in the example: see :doc:`../glTF2/glTF2-loading`.
* EnTT integration: see :doc:`../ecs/entt-intro`.
* Octree material assignments and a reusable template library:
  see :doc:`../octree/octree-material-system` and
  :doc:`../octree/octree-templates`.

When implementing one of these, update its status page and add an executable
example or focused test. Dependency declarations and sample assets alone do
not establish runtime support.
