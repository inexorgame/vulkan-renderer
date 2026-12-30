Variable Abbreviation Guidelines
================================

Use descriptive names for new concepts and retain established Vulkan
abbreviations where they make the code easier to compare with the API.
Common examples in the implementation are:

.. list-table::
   :header-rows: 1

   * - Name
     - Meaning
   * - ``cmd_buf``
     - Command buffer
   * - ``ci``
     - Vulkan create-info structure
   * - ``img``
     - Image
   * - ``ubo``
     - Uniform buffer object
   * - ``mvp``
     - Model/view/projection
   * - ``m_``
     - Member-variable prefix

Avoid ambiguous abbreviations for ownership, frame-slot indices, and acquired
image indices. For example, ``current_frame_slot`` communicates a different
concept from ``image_index``. Prefer the names used by the surrounding class
and expand unfamiliar acronyms in prose.
