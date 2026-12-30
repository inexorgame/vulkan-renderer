Octree Material System
======================

The current octree renderer uses vertex colors, not a material registry.
``OctreeVertex`` contains a position and color. The example generates colors
while converting octree polygons into vertices, and the graphics pipeline
passes them to the fragment shader.

Cube geometry does not currently carry persistent per-face material
assignments, texture references, or physically based material parameters.
The texture files in ``assets`` do not automatically become octree materials.

An extension must define how material identifiers are stored in geometry and
serialized, how faces map to resources, and how descriptors/shaders consume
them. Update CPU geometry generation, GPU vertex data, and serialization
together rather than adding shader bindings alone.

See :doc:`octree-intro`, :doc:`../vulkan-cpp/descriptors`,
and :doc:`../vulkan-cpp/textures`.
