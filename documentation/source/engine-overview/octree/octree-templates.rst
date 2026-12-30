Octree Template System
======================

There is no named template/prefab library or template-instance relationship
in the current octree model. The available reuse operation is ``Cube::clone()``:
it produces an independent root and recursively copies its geometry.

Use cloning when you need an editable copy. Editing the clone does not update
the original, and later edits to the original do not propagate to copies.
The octree also supports rotations and NXOC serialization; see the generated
:cpp:class:`inexor::vulkan_renderer::octree::Cube` and
:cpp:class:`inexor::vulkan_renderer::serialization::NXOCParser` references.

A future template system would need stable asset identity, instance overrides,
serialization rules, and propagation/invalidation semantics. Those are not
provided by copying a ``shared_ptr``, which only shares the same object.
