Rendergraph: A Generic Abstraction for Rendering
================================================

The :cpp:class:`inexor::vulkan_renderer::render_graph::RenderGraph` owns buffers,
textures, descriptor resources, graphics pipelines, and passes. Render modules
register related passes and pipeline-building callbacks. The example uses an
octree module followed by an ImGui module.

Ownership and Initialization
----------------------------

Create the instance, window/surface, and device before creating the graph.
The graph holds a device reference, so the device must outlive it.
:cpp:class:`inexor::vulkan_renderer::render_graph::RenderModule` holds shared
ownership of the graph; module callbacks may capture renderer state, which
must remain valid until the module is destroyed.

1. Register buffers and textures with update callbacks.
2. Register descriptor layouts and writes for those resources.
3. Register pipeline builders and graphics passes.
4. Call ``compile()`` to build pipelines, texture dependencies, and recording tasks.
5. Call ``render()`` for each frame.

Resource registration generally returns weak pointers. Lock them before use;
do not assume that a graph resource survives graph teardown or rebuilding.
Render modules must be destroyed before their captured renderer state.

Frame Execution
---------------

.. mermaid::

   flowchart TD
       A[Collect deferred releases] --> B[Wait for current frame slot]
       B --> C[Acquire swapchain images]
       C --> D[Update resources and descriptors]
       D --> E[Record graphics passes]
       E --> F[Submit graphics work]
       F --> G[Present and advance frame slot]

The graph first waits until its current frame slot is reusable and acquires
swapchain images. It invokes resource-update callbacks, prepares uploads and
descriptor writes, and records the passes. Graphics submission waits for
image acquisition and any separate upload submission. The returned fence
protects frame-local resources and deferred destruction.

The pass callback is responsible for binding pipelines, descriptor sets,
vertex/index buffers, and issuing draw commands. The graph does not infer
these bindings. See :doc:`../vulkan-cpp/dynamic-rendering` and
:doc:`../vulkan-cpp/synchronization-A`.

Recording and Invalidation
--------------------------

Taskflow can record pass command buffers in parallel. Secondary-command-buffer
caching is opt-in per pass through ``cache_secondary_command_buffer()``.
Enable it only when changes to draw counts, push constants, or other recorded
commands invalidate the cached recording. ImGui leaves caching disabled because
its commands change each frame; the octree renderer explicitly invalidates
its pass when geometry changes.

Use ``--no-cmd-buf-cache`` or ``--one-cmd-buf`` to compare recording paths;
see :doc:`../debugging/cla`.

Current Limits
--------------

``check_for_cycles()`` and ``sort_graphics_passes_by_order()`` are not implemented.
Passes execute in registration order: this is not yet an automatically scheduled
dependency DAG. Register producers before consumers. Resource aliasing and a
general compute-pass scheduler are not provided.

Implementation Examples
-----------------------

* :cpp:class:`inexor::vulkan_renderer::render_graph::GraphicsPassBuilder`
  declares attachments, buffer access, and a recording callback.
* :cpp:class:`inexor::vulkan_renderer::render_modules::octree::OctreeRenderer`
  demonstrates static geometry and per-frame camera uniforms.
* :cpp:class:`inexor::vulkan_renderer::render_modules::imgui::ImGuiRenderer`
  demonstrates dynamic vertex/index data and a sampled font texture.
