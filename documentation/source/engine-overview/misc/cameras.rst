Camera Class
============

:cpp:class:`inexor::vulkan_renderer::tools::Camera` stores position, orientation,
movement state, and view/projection matrices. The only implemented
``CameraType`` is ``LOOK_AT``; this is not an interchangeable family of camera
controllers yet.

Coordinate and Update Conventions
---------------------------------

The default front vector points along +X, right along +Y, and up along +Z.
The constructor accepts position, yaw/pitch in degrees, and window dimensions.
Input updates movement state and rotation; ``update(delta_time)`` applies
movement using elapsed seconds.

View/projection accessors refresh dirty matrices. On resize, update the aspect
ratio from the framebuffer dimensions. Near/far planes and zoom affect the
projection; keep them appropriate for the scene scale.

The octree renderer uploads model/view/projection matrices to its per-frame
uniform buffer. It flips the projection's Y component for Vulkan rendering.
Avoid applying that correction a second time in client code.

The camera is not thread-safe. Update it on the application thread and avoid
mutating it while recording callbacks read its state.
See :doc:`input`, :doc:`time-step`, and :doc:`../vulkan-cpp/descriptors`.
