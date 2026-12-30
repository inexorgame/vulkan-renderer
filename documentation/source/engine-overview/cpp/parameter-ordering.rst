Parameter Ordering Guidelines
=============================

Follow the nearest existing API rather than introducing a new ordering rule
for each wrapper. Vulkan resource constructors commonly take the device
first, a debug name next, and resource-specific settings afterward.
Optional behavior follows required inputs and may have a default value.

For example, ``RenderGraph(Device&, bool, bool, uint32_t)`` starts with its
required device and then supplies defaults for command-buffer behavior and
frame count. Texture creation places usage/format before dimensions and its
optional update callback.

Use builder methods when a long sequence of scalar arguments would be hard
to read. Keep declaration, definition, documentation, and callers consistent
when changing an order. Do not reorder an established API solely to fit a
style preference.
