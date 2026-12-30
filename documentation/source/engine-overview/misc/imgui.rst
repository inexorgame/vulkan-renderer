ImGui Integration
=================

:cpp:class:`inexor::vulkan_renderer::render_modules::imgui::ImGuiRenderer`
integrates Dear ImGui through a render module. It owns the ImGui context,
loads the font, creates its texture/descriptor resources, and registers an
overlay pass after scene rendering.

Per-Frame Work
--------------

The application supplies a callback that creates the overlay widgets.
The renderer collects ImGui draw lists into vertex and index arrays, uploads
them through per-frame host-visible graph buffers, and records indexed draws
with the required clip rectangles.

The pass uses alpha blending and dynamic viewport/scissor state. It leaves
secondary-command-buffer caching disabled because UI geometry, draw counts,
and clipping change between frames.

The font atlas uses ``assets/fonts/NotoSans-Bold.ttf`` and is uploaded as
RGBA pixels. Keep the working directory correct; see :doc:`assets`.
This implementation binds the font descriptor; it is not a general
application texture-registration API.

When extending the overlay, build widgets through the supplied callback rather
than creating a second ImGui context. Keep input handling on the window thread
and respect the application's UI/camera interaction rules.
