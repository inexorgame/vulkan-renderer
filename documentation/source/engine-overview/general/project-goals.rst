Project Goals and Current Scope
===============================

Inexor is an experimental C++20/Vulkan renderer for an octree-based game engine.
It targets Windows and Linux, using Vulkan 1.3 rather than maintaining multiple
graphics backends.

The current example demonstrates editable octree geometry, collision queries,
a camera, and an ImGui overlay. C++ wrappers manage Vulkan object lifetime,
while the :doc:`rendergraph` coordinates resource updates and graphics passes.

This is not a complete game engine or stable application framework. In
particular, the current runtime has no integrated glTF scene renderer, ECS,
or general octree material system. See :doc:`roadmap` for the distinction
between working components and extension points.

For development, prefer explicit ownership, understandable synchronization,
and measured performance changes. Start with :doc:`../../getting-started`
and :doc:`../cpp/code-design`.
