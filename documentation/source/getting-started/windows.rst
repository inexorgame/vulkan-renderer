Building on Windows
===================

Prerequisites
-------------

Install Visual Studio 2026 with the **Desktop development with C++** workload,
the Windows SDK, Git, CMake 4.2 or newer, and the Vulkan SDK.
Use PowerShell in a Visual Studio developer environment.
Confirm that ``cmake --version`` and ``glslangValidator --version`` work.

Quickstart
----------

.. code-block:: powershell

   git clone https://github.com/inexorgame/vulkan-renderer.git
   Set-Location vulkan-renderer
   cmake --preset windows-msvc -B build
   cmake --build build --config Debug --target inexor-vulkan-renderer-example
   .\build\example-app\inexor-vulkan-renderer-example.exe

Run each command only after the previous command succeeds.
Keep the repository root as the working directory when starting the executable.
Both Debug and Release executables are written into ``build\example-app``;
building another configuration replaces the executable at that location.

The Visual Studio generator is multi-configuration: choose Debug or Release
with ``--config``, not ``CMAKE_BUILD_TYPE``. For a release build:

.. code-block:: powershell

   cmake --build build --config Release --target inexor-vulkan-renderer-example

IDE Workflow
------------

Open the generated solution in the build directory, select the desired
configuration, and set ``inexor-vulkan-renderer-example`` as the startup project.
CMake sets the debugger working directory to the repository root. Build the
example target and press F5 to debug.

If using CMake GUI, select the repository as the source directory and a separate
build directory. Choose **Visual Studio 18 2026**, architecture **x64**, configure,
set the desired ``INEXOR_BUILD_*`` options, configure again, then generate.
Python and Doxygen are only needed if documentation is enabled.

Clang Alternative
-----------------

The ``windows-clang-debug`` and ``windows-clang-release`` presets use Ninja.
They require Clang and Ninja on ``PATH`` as well as the Windows SDK and Visual
Studio development environment. Use a separate build directory when changing
generators:

.. code-block:: powershell

   cmake --preset windows-clang-debug -B build-clang
   cmake --build build-clang --target inexor-vulkan-renderer-example
   .\build-clang\example-app\inexor-vulkan-renderer-example.exe

Continue with :doc:`../engine-overview/development/unit-tests`.
