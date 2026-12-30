Time Step
=========

:cpp:class:`inexor::vulkan_renderer::tools::TimeStep` measures elapsed time
using ``std::chrono::high_resolution_clock``.
``time_step()`` returns seconds since its preceding call and advances the
stored timestamp. ``time_step_since_initialisation()`` returns seconds since
construction without resetting that timestamp.

Read the frame delta once and pass the same value to systems updated in that
frame. Calling ``time_step()`` independently for each system would give each
one a different interval.

The camera's ``update(float delta_time)`` scales movement by elapsed seconds,
so movement is not expressed as a fixed distance per rendered frame.
This is a variable-step model, not a fixed-step physics accumulator.
Frame limiting and VSync are separate controls; see :doc:`../debugging/cla`.

Do not use CPU delta time as GPU execution time. GPU timings come from query
results and may become available later than the frame's CPU work.
