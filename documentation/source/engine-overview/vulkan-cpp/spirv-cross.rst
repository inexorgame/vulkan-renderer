Shader Reflection with SPIRV-Reflect
====================================

Despite this page's historical URL, the current renderer uses **SPIRV-Reflect**,
not SPIRV-Cross. The dependency is declared in ``cmake/dependencies.cmake``.

``get_shader_stage(std::span<const char>)`` creates a reflection module from
SPIR-V, retrieves the shader-stage flag, and destroys the reflection module.
The shader wrapper uses that result when preparing pipeline shader-stage
information.

This is stage detection, not automatic generation of vertex inputs,
descriptor-set layouts, or push-constant ranges. Those interfaces are still
specified explicitly by the render modules. See :doc:`shaders`,
:doc:`pipelines`, and :doc:`descriptors`.
