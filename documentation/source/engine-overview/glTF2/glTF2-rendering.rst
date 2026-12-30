Rendering glTF2 Models
======================

There is no glTF-specific render module in the current implementation.
The available modules render octree vertex/color geometry and ImGui.
A sample glTF file in the assets directory is not evidence of a supported
material or animation path.

To integrate a decoded model, a renderer would need vertex/index graph
buffers, explicit descriptor layouts, compatible shaders/pipelines, and a
pass callback that binds resources and draws each primitive.
Use the octree module as a structural example, not as a glTF material renderer.

Material textures, physically based shading, skins, morph targets, and
animations require their own implementation and tests before being advertised.
Resource replacement must respect per-frame descriptor state and deferred
GPU destruction.

See :doc:`glTF2-loading`, :doc:`../general/rendergraph`,
and :doc:`../vulkan-cpp/pipelines`.
