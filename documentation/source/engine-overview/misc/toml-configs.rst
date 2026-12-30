TOML configuration files
========================

The example reads ``assets/configuration/renderer.toml`` using toml++ at startup.
The path is relative to the working directory. Parsing errors propagate to the
application's error handling; the file is not hot-reloaded.

Implemented Settings
---------------------

``ExampleApp::load_toml_configuration_file`` reads the following values:

.. list-table::
   :header-rows: 1

   * - Key
     - Behavior when omitted
   * - ``title``
     - Empty title in the startup log
   * - ``application.window.mode``
     - ``windowed``
   * - ``application.window.width``
     - ``1280``
   * - ``application.window.height``
     - ``720``
   * - ``application.window.name``
     - ``Undefined Window Title!``

Window modes are ``windowed``, ``windowed_fullscreen``, and ``fullscreen``.
An unrecognized mode logs a warning and uses windowed mode. The checked-in
file explicitly sets a height of 900, which differs from the omitted-key
default.

.. literalinclude:: ../../../../assets/configuration/renderer.toml
   :language: toml
   :start-at: [application.window]
   :end-at: name = "Inexor vulkan-renderer"

Unused Entries
--------------

The shader, texture, glTF model, application-name, and engine-name tables in
the sample file are not consumed by this loader. Adding entries there does
not load models or replace the render modules' hard-coded shader paths.
Runtime command-line controls such as MSAA, VSync, GPU choice, and frame count
are documented in :doc:`../debugging/cla`.
