Debugging Vulkan Wrappers
=========================

Start with the first validation error, not the later rendering symptoms.
The device and command wrappers attach object names and pass debug labels
so logs and captures can be related to graph resources.

1. Build Debug and enable the SDK validation layer described in
   :doc:`../debugging/validation-layers`.
2. Keep the repository root as the working directory and reproduce the issue.
3. Inspect :doc:`../debugging/logging` and capture a frame with
   :doc:`../debugging/renderdoc`.
4. Check attachment formats/layouts, descriptor bindings, draw counts, and
   synchronization around the first incorrect pass.
5. Compare with ``--no-cmd-buf-cache`` and ``--one-cmd-buf`` when investigating
   stale commands or recording-path differences.

Exceptions include Vulkan result information and source location; see
:doc:`error-handling`. A clean validation log is useful evidence but does not
by itself prove rendering correctness or the absence of synchronization bugs.
