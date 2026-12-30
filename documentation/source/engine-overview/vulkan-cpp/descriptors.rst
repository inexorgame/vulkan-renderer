Resource Descriptor Management
==============================

Descriptors connect shader bindings to buffers, image views, and samplers.
The graph's
:cpp:class:`inexor::vulkan_renderer::render_graph::ResourceDescriptorManager`
coordinates layout creation, allocation, and descriptor writes.

Resource Registration
---------------------

``RenderGraph::add_resource_descriptor()`` has convenience overloads for
buffers and textures. More complex bindings use layout and write callbacks.
Use :cpp:class:`inexor::vulkan_renderer::wrapper::descriptors::DescriptorSetLayoutBuilder`
to describe binding types and shader-stage visibility, and
:cpp:class:`inexor::vulkan_renderer::wrapper::descriptors::WriteDescriptorSetBuilder`
to describe the resources bound to them.

The octree renderer binds a uniform buffer to its vertex shader. The ImGui
renderer binds its font texture to the fragment shader. Layouts are configured
explicitly, not inferred from shader reflection.

Frame Safety
------------

:cpp:class:`inexor::vulkan_renderer::wrapper::descriptors::PerFrameDescriptorSets`
keeps sets for the frame slots. The graph synchronizes the current slot before
updating its descriptors, rather than overwriting descriptors still used by an
earlier frame. Resource recreation marks descriptor state dirty and can
invalidate cached command buffers.

Bind the descriptor resource inside the pass recording callback. Retain the
layout compatibility between shader, pipeline, and set when changing a binding.
For descriptor-indexing limits, see :doc:`bindless-rendering`.
