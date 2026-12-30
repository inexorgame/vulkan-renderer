Engine Metadata
===============

The root ``CMakeLists.txt`` defines engine/application names, version
components, team name, and license text. Configuration also runs
``git describe --always --abbrev=7`` to capture the current revision.

``src/CMakeLists.txt`` configures ``include/inexor/vulkan-renderer/meta/meta.hpp.in``
into the build tree. The generated header exposes string and packed Vulkan
versions, the Git revision, license, and a Debug/Release build label.
Include the generated header through the core library's include directories;
do not edit the build-tree copy.

The Sphinx configuration reads the engine version components from the same
root CMake file, avoiding a separate handwritten documentation release number.

Windows Resource File Configuration
-----------------------------------

On MSVC builds, ``platform/windows`` generates the Windows resource file.
The example, tests, and benchmarks include that generated resource in their
executables. Update the CMake metadata and resource template together when
changing Windows executable metadata, then reconfigure before rebuilding.
