Engine Unit Tests
=================

Google Test covers CPU-side components including octree geometry/collision,
pool allocation, GPU selection, queue selection, and swapchain settings.
The tests run in CI on Windows and Linux.

Build and Run
-------------

From the repository root, enable tests in an existing configured build:

.. code-block:: console

   cmake -S . -B build -DINEXOR_BUILD_TESTS=ON
   cmake --build build --config Debug --target inexor-vulkan-renderer-tests

Run on Windows with the Visual Studio generator:

.. code-block:: powershell

   .\build\tests\Debug\inexor-vulkan-renderer-tests.exe

Run on Linux with Ninja:

.. code-block:: bash

   ./build/tests/inexor-vulkan-renderer-tests

A successful run exits with status 0 and ends with a ``[  PASSED  ]`` summary.
The test count changes as coverage grows; do not compare it to an old screenshot.
The current build does not register tests with CTest: run the executable directly.

List and Filter Tests
---------------------

Append ``--gtest_list_tests`` to list available suites. Append
``--gtest_filter=SuiteName.TestName`` to run one listed test, or
``--gtest_filter=SuiteName.*`` to run a suite. On PowerShell, quote arguments
containing wildcard patterns. To reproduce a failure, record the full command,
configuration, and failing assertion output.

Adding Tests
------------

Add focused cases in the corresponding file under ``tests``. New files also
need an entry in ``tests/CMakeLists.txt``. Use synthetic device/queue properties
for selection tests rather than depending on the developer's installed GPU.
Keep timing measurements in :doc:`benchmarks`, not pass/fail unit tests.
