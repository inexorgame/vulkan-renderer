Readable Vulkan Values
======================

``tools/representation.hpp`` declares helpers used by logs and exceptions.
``as_string(T)`` maps supported Vulkan values to readable text, and
``get_vk_object_type(handle)`` identifies supported Vulkan handle types for
debug naming.

These helpers centralize conversions that would otherwise be duplicated in
device queries, error messages, and debug output. They are not a serializer
and should not be used as a stable on-disk representation.

When supporting another Vulkan value, update the corresponding implementation
in ``tools/representation.cpp`` and use it at the call site instead of adding
another local switch. Unknown handle types map to ``VK_OBJECT_TYPE_UNKNOWN``;
do not infer successful object identification from that result.

See :doc:`../vulkan-cpp/error-handling` and :doc:`../debugging/logging`.
