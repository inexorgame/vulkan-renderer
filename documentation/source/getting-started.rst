.. _GETTING_STARTED:

Getting Started
===============

The example application demonstrates octree rendering, camera controls, and an
ImGui overlay. Start here to build and run it; no documentation tools are
required for an engine-only build.

.. _SUPPORTED_PLATFORMS:

Requirements
------------

* Windows 11 or Linux with a Vulkan-capable graphics driver.
* A GPU supporting Vulkan 1.3 and the features requested by the renderer.
  See :doc:`engine-overview/misc/gpu-selection` for device selection.
* Git, a C++20 compiler, and CMake **3.25 or newer**. The Visual Studio 2026
  generator additionally requires CMake **4.2 or newer**.
* The `Vulkan SDK <https://vulkan.lunarg.com/sdk/home>`__, including
  ``glslangValidator`` on ``PATH``.

The current Windows preset targets **Visual Studio 2026**. Linux CI uses
**Ubuntu 24.04**, GCC 14, and Clang 20. Use a recent graphics driver; installing
the SDK does not install a driver. macOS/iOS and Android are not supported.

.. _BUILD_INSTRUCTIONS:

Build and Run
-------------

Choose a platform for prerequisite installation and a copyable quickstart:

.. toctree::
   :maxdepth: 1

   getting-started/windows
   getting-started/linux

Run the executable **from the repository root**, not its build directory.
Configuration, fonts, and compiled shaders are resolved relative to the
working directory. A successful launch opens a window containing colored
octree geometry and the performance overlay.

.. figure:: images/example-app/example-app-1.png
   :alt: Example application displaying colored octree geometry and an ImGui overlay.
   :width: 800px

   Example rendering; the overlay and geometry may differ between revisions.

Use ``--help`` to list runtime options. Continue with
:doc:`engine-overview/debugging/cla`, :doc:`engine-overview/misc/input`, and
:doc:`engine-overview/misc/toml-configs`.

Build Options and Targets
-------------------------

Pass options when configuring, for example ``-DINEXOR_BUILD_TESTS=ON``.
The engine presets enable tests and benchmarks; the defaults below apply to
a configuration without a preset.

.. list-table::
   :header-rows: 1
   :widths: 40 45 15

   * - CMake option
     - Purpose
     - Default
   * - ``INEXOR_BUILD_EXAMPLE``
     - Build the example application
     - ``ON``
   * - ``INEXOR_BUILD_TESTS``
     - Build Google Test tests
     - ``OFF``
   * - ``INEXOR_BUILD_BENCHMARKS``
     - Build Google Benchmark benchmarks
     - ``OFF``
   * - ``INEXOR_BUILD_DOCUMENTATION``
     - Add Sphinx documentation targets
     - ``OFF``
   * - ``INEXOR_BUILD_DOCUMENTATION_USE_VENV``
     - Create a documentation Python environment
     - ``ON``

Targets are ``inexor-vulkan-renderer-core-lib``,
``inexor-vulkan-renderer-example``, ``inexor-vulkan-renderer-tests``,
``inexor-vulkan-renderer-benchmarks``, and ``inexor-shaders``.
For documentation targets and dependencies, see
:doc:`contributing/contribute-documentation`.
Compiler color diagnostics use CMake's ``CMAKE_COLOR_DIAGNOSTICS`` setting,
not the removed ``INEXOR_FORCE_COLORED_OUTPUT`` option.

Next Steps
----------

* :doc:`engine-overview/development/unit-tests`: build and filter tests.
* :doc:`engine-overview/development/benchmarks`: measure CPU components.
* :doc:`engine-overview/general/rendergraph`: understand frame execution.
* :doc:`engine-overview/debugging/renderdoc`: capture a frame.

Troubleshooting
---------------

``glslangValidator`` not found
   Install the Vulkan SDK and expose its tools in the current shell, then
   configure again.

Configuration, font, or shader file not found
   Check the working directory and build ``inexor-shaders``. See
   :doc:`engine-overview/misc/assets` for the paths used at runtime.

No suitable GPU or validation errors
   Update the driver, check :doc:`engine-overview/misc/gpu-selection`, and
   include the GPU name, driver version, and log in a bug report.

Dependency download fails
   CMake downloads third-party sources on first configuration. Check network
   access and the first download error before retrying.

For help, `open an issue <https://github.com/inexorgame/vulkan-renderer/issues>`__
with the commands and complete error output, or use
:doc:`contact/main`.
