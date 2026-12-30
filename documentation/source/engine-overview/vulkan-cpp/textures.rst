Texture Management and Compressed Image Formats
===============================================

The :cpp:class:`inexor::vulkan_renderer::render_graph::Texture` describes a
sampled texture or a color, depth, or stencil attachment. It holds the format,
extent, channel count, sample count, image resources, and descriptor image
information. Low-level images and samplers use RAII wrappers.

Upload Lifecycle
----------------

Register a texture with ``RenderGraph::add_texture()`` and provide an update
callback when CPU data needs uploading. The callback calls ``request_update``
with a pointer and byte count. Keep the source data valid until the graph has
copied it into staging memory; requesting an update is not an immediate upload.

The graph creates images, stages the bytes, records copies, and establishes
the resulting layout/access dependencies. The ImGui font atlas is the working
example: ImGui supplies RGBA pixels and the renderer uploads them once.
See :doc:`../misc/imgui` and :doc:`synchronization-B`.

Attachments and Resizing
------------------------

Attachment textures track frame-local backing resources. Resizing marks a
texture for recreation; dependent passes and descriptors must then be updated.
MSAA color attachments have multisampled storage and resolve into the output
image. Match the sample count and format in :doc:`pipelines`.

Image File Formats
------------------

The current texture API accepts pixel data; it is not a general asset importer.
The sample JPEG/PNG files and stb dependency do not establish support for
loading every file listed in the TOML configuration.
There is no integrated compressed-texture asset pipeline or automatic
mipmap-generation interface documented by this implementation.
See :doc:`../misc/assets` for what the example actually loads.
