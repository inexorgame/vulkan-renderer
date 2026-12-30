Loading glTF2 Models
====================

The repository contains sample glTF assets and a tinygltf dependency
declaration, but the current example does not invoke a glTF loader.
The ``glTFmodels.files`` configuration table is not consumed.
Do not expect adding a model path there to load a scene.

The example instead generates octree geometry and passes vertices/indices to
the octree renderer. See :doc:`../misc/assets` and
:doc:`../octree/octree-intro`.

Integration Boundary
---------------------

A loader would need to decode buffers/accessors, apply scene-node transforms,
validate primitive/index data, and translate material/image references into
renderer resources. Keep CPU parsing separate from GPU uploads so invalid
assets can be reported before allocating rendering resources.

The next stage is described in :doc:`glTF2-rendering`; neither page describes
an already available glTF API.
