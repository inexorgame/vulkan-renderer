Bindless Rendering: Current Status
==================================

The renderer currently uses explicit descriptor layouts and per-frame
descriptor sets. It does not expose a bindless resource table or a shader
resource-index allocation API.

The term *bindless* usually describes shader access to large descriptor arrays
through indices instead of rebinding individual resources for each draw.
This requires deliberate feature negotiation, descriptor array bounds,
update rules, and resource lifetime tracking. Vulkan 1.3 support alone does
not establish that every desired descriptor-indexing feature is enabled.

Use :doc:`descriptors` for the supported path. A future bindless implementation
would need to extend descriptor layout/allocation, shader interfaces, and
deferred resource release together. It must not recycle a resource index
while an in-flight frame can still reference it.
