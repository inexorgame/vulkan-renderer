Engine Benchmarking
===================

Google Benchmark measures CPU-side octree collision operations. These are
performance measurements, not unit tests or measurements of GPU frame time.

From a configured build, enable benchmarks and use Release:

.. code-block:: console

   cmake -S . -B build -DINEXOR_BUILD_BENCHMARKS=ON
   cmake --build build --config Release --target inexor-vulkan-renderer-benchmarks

Windows (Visual Studio):

.. code-block:: powershell

   .\build\benchmarks\Release\inexor-vulkan-renderer-benchmarks.exe

Linux (configure with ``-DCMAKE_BUILD_TYPE=Release`` first):

.. code-block:: bash

   ./build/benchmarks/inexor-vulkan-renderer-benchmarks

Output contains the benchmark name, elapsed time, CPU time, and iteration
count. List cases with ``--benchmark_list_tests=true`` and select them with
``--benchmark_filter=<regex>``. Save machine-readable results with
``--benchmark_out=results.json --benchmark_out_format=json``.

Compare the same workload, compiler, configuration, and machine with other
applications idle. Record the commit and command with the result. A successful
exit does not prove a performance improvement; compare repeated measurements.
For GPU work, use :doc:`../debugging/renderdoc` and the runtime performance overlay.
