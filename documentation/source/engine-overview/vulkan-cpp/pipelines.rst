Graphics Pipeline Management
============================

The :cpp:class:`inexor::vulkan_renderer::wrapper::pipelines::GraphicsPipelineBuilder`
collects shader stages, vertex input, blending, depth/stencil state, viewport,
scissor, multisampling, descriptor layouts, and push constants.
``build(name)`` returns an owning graphics-pipeline wrapper.

Creation
--------

Register a pipeline-building callback on a render module. The render graph
calls it during ``compile()`` after descriptor layouts are available.
Store the returned pipeline in renderer state for the pass callback to bind.
Keep shader wrappers alive while the builder needs their shader modules.

For an implementation to follow, see
:cpp:class:`inexor::vulkan_renderer::render_modules::octree::OctreeRenderer`.
Its vertex input contains position and color, and its vertex-stage descriptor
references the model/view/projection uniform buffer.
The ImGui pipeline instead uses position, UV, and packed color attributes,
alpha blending, and vertex-stage push constants.

Compatibility and Lifetime
--------------------------

Attachment formats and sample counts must match the
:doc:`dynamic-rendering` attachments. Shader bindings must match
:doc:`descriptors`; reflection does not construct layouts automatically.
Dynamic viewport/scissor state must be set in recorded commands.

The device provides a
:cpp:class:`inexor::vulkan_renderer::wrapper::pipelines::PipelineCache`
to reuse Vulkan pipeline compilation data. This is separate from cached
command buffers. Do not destroy a pipeline while submitted commands still use
it; graph teardown and recreation must respect outstanding submissions.
