Building on Linux
=================

Ubuntu 24.04 (CI Baseline)
--------------------------

Install the build tools and GLFW's X11/Wayland development dependencies:

.. code-block:: bash

   sudo apt update
   sudo apt install git cmake ninja-build gcc-14 g++-14 pkg-config \
       xorg-dev libgl1-mesa-dev libwayland-dev libxkbcommon-dev

Install the `Vulkan SDK <https://vulkan.lunarg.com/sdk/home>`__ following
`LunarG's Linux instructions <https://vulkan.lunarg.com/doc/view/latest/linux/getting_started.html>`__.
For the SDK archive distribution, source its ``setup-env.sh`` in the shell
used to configure and build. Check ``glslangValidator --version`` and
``vulkaninfo --summary`` before proceeding.

Quickstart
----------

.. code-block:: bash

   git clone https://github.com/inexorgame/vulkan-renderer.git
   cd vulkan-renderer
   cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug \
       -DCMAKE_CXX_COMPILER=g++-14
   cmake --build build --target inexor-vulkan-renderer-example
   ./build/example-app/inexor-vulkan-renderer-example

Run each command only after the previous command succeeds. The final command
must run from the repository root, where ``assets`` and ``shaders`` reside.

For Release, configure a separate directory with ``-DCMAKE_BUILD_TYPE=Release``.
For Clang, install Clang 20 and select ``-DCMAKE_CXX_COMPILER=clang++-20``.
The ``linux-gcc-debug``, ``linux-gcc-release``, ``linux-clang-debug``, and
``linux-clang-release`` presets are alternatives when ``g++`` or ``clang++``
on ``PATH`` already selects the desired compiler. These presets use the
``lld`` linker and enable tests and benchmarks.

Other Distributions (Not Continuously Tested)
---------------------------------------------

The engine needs a C++20 compiler with the standard-library features used by
the project, CMake 3.25 or newer, Ninja, Git, Vulkan SDK tools, and the
development headers for GLFW's X11 and Wayland backends. Package names and
compiler versions differ; the following are installation starting points,
not CI-tested package recipes.

Debian
   Install a sufficiently recent compiler and CMake through supported Debian
   repositories or backports. Follow LunarG's instructions for SDK availability
   on your Debian release.

Arch Linux
   Use current ``base-devel``, ``cmake``, ``ninja``, and ``git`` packages.
   Install Vulkan tools/headers, shader tools, and the X11/Wayland development
   dependencies using the distribution's package documentation.

Fedora
   Install ``gcc-c++``, ``cmake``, ``ninja-build``, and ``git`` together with
   Vulkan development/shader packages and X11/Wayland development packages.

Gentoo
   Use the distribution's CMake, Ninja, Vulkan, and compiler packages.
   Ensure the selected GLFW backend dependencies are available.

When your compiler names differ from the Ubuntu presets, configure explicitly:

.. code-block:: bash

   cmake -S . -B build-local -G Ninja -DCMAKE_BUILD_TYPE=Debug \
       -DCMAKE_CXX_COMPILER=g++ -DINEXOR_BUILD_EXAMPLE=ON
   cmake --build build-local --target inexor-vulkan-renderer-example
   ./build-local/example-app/inexor-vulkan-renderer-example

Report the distribution/version, compiler, SDK, and exact command when sharing
a successful recipe or reporting a failure.

Documentation Dependencies
--------------------------

Documentation is optional and can be built without the renderer, SDK, or GPU.
Install Python 3.13 with venv support and Doxygen, then follow
:doc:`../contributing/contribute-documentation`.
