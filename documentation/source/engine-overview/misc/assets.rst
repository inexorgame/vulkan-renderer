Assets
======

The example loads files using paths relative to the current working directory.
For development, launch it from the repository root. Visual Studio's generated
debugger configuration sets that directory automatically.

Files Used by the Example
-------------------------

* ``assets/configuration/renderer.toml`` supplies window settings.
* ``assets/fonts/NotoSans-Bold.ttf`` supplies the ImGui font atlas.
* ``shaders/main.vert.spv`` and ``shaders/main.frag.spv`` draw the octree.
* ``shaders/ui.vert.spv`` and ``shaders/ui.frag.spv`` draw ImGui.

The shader build writes SPIR-V beside the GLSL sources. Rebuild
``inexor-shaders`` after shader changes; do not assume shader binaries live
beside the executable.

Sample Versus Runtime Assets
----------------------------

``assets/textures`` and ``assets/models`` contain samples, but the current
example does not load every texture/model entry in the configuration.
Its world geometry is generated procedurally.
See :doc:`toml-configs`, :doc:`../glTF2/glTF2-loading`, and
:doc:`../vulkan-cpp/textures` for the supported data paths.

There is no asset registry, hot-reload service, or packaged-resource lookup
layer. If packaging the application, preserve the relative resource layout
and launch working directory. Include the required asset licenses, including
the font license in ``assets/fonts/LICENSE.txt``.
