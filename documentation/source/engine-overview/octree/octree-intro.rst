Octree Introduction
===================

An octree subdivides a cube-shaped region into eight child regions.
:cpp:class:`inexor::vulkan_renderer::octree::Cube` stores its type, size,
position, edge indentations, and children.

Node Types and Ownership
------------------------

``EMPTY`` contains no geometry, ``SOLID`` is filled, ``NORMAL`` represents
indented geometry, and ``OCTANT`` contains children.
Children are owned through shared pointers; the parent link is weak to avoid
an ownership cycle. Geometry nodes cache generated polygons.

The example creates multiple procedural roots, gathers polygons, and builds
the vertex/index arrays passed to the octree render module. Collision queries
operate on the spatial hierarchy rather than requiring a GPU readback.
Geometry edits must invalidate derived polygon data and the renderer's
recorded draw state.

Further Reading
---------------

* :doc:`octree-collision`: picking and geometric collision queries.
* :doc:`octree-file-format`: terminology and format design.
* :doc:`octree-binary-format-specification`: binary format notation.
* :doc:`octree-templates`: cloning and reusable geometry limits.
* :doc:`octree-material-system`: current vertex-color rendering.
    Read `pull request 423 <https://github.com/inexorgame/vulkan-renderer/pull/423>`__.

