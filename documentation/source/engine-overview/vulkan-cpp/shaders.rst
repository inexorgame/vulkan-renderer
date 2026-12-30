Shader Management
=================

CMake's ``inexor-shaders`` target invokes ``glslangValidator -V`` for the
GLSL files in ``shaders/CMakeLists.txt``. The example depends on this target.
Compiled ``.spv`` files are currently written beside the GLSL source files,
not into the executable directory.

Runtime Loading
---------------

:cpp:class:`inexor::vulkan_renderer::wrapper::shaders::Shader` loads SPIR-V and
owns a Vulkan shader module. The octree module loads ``main.vert.spv`` and
``main.frag.spv``; ImGui loads ``ui.vert.spv`` and ``ui.frag.spv``.
Their paths are relative to the working directory, which must be the
repository root for a development run.

Adding a Shader
---------------

1. Add the GLSL source to ``shaders`` and the CMake shader list.
2. Build ``inexor-shaders`` and fix compiler errors.
3. Load the resulting SPIR-V through a shader wrapper.
4. Add it to the appropriate pipeline builder and match vertex attributes,
   descriptor bindings, and push constants to the shader interface.
5. Rebuild/restart the example and inspect validation output.

There is no automatic shader hot-reload workflow. Stage detection uses
:doc:`spirv-cross`; descriptor layouts remain explicit.
