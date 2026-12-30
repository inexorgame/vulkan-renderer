RenderDoc Graphics Debugger
===========================

- `RenderDoc <https://renderdoc.org/>`__ is a powerful, free, and open-source graphics debugger for Vulkan and other APIs.
- You can read more details in `RenderDoc's documentation <https://renderdoc.org/docs/getting_started/quick_start.html>`__.

RenderDoc Tutorial for Windows
------------------------------

- If you encounter a graphics bug or you would like to analyze how ``inexor-vulkan-renderer-example`` works, you can run it easily in RenderDoc by following these steps on Windows:

**STEP 1**: Download, install, and open RenderDoc:

.. figure:: ../../images/renderdoc/renderdoc-win-1.png
    :width: 800
    :alt: RenderDoc main window before launching an application.

    Open RenderDoc to begin a capture session.

**STEP 2**: Build ``inexor-vulkan-renderer-example`` in Microsoft Visual Studio.

**STEP 3**: In RenderDoc, go to "Launch Application" (or press ``CTRL+N``).

.. figure:: ../../images/renderdoc/renderdoc-win-2.png
    :width: 800
    :alt: RenderDoc menu with the Launch Application command.

    Select Launch Application or press Ctrl+N.

This tab will open in RenderDoc:

.. figure:: ../../images/renderdoc/renderdoc-win-3.png
    :width: 800
    :alt: Launch Application tab with executable, working directory, and argument fields.

    The launch tab holds the settings for the process being captured.

**STEP 4**: Specify the path to the ``inexor-vulkan-renderer-example`` executable and also the working directory. If you have several gpus and you would like to use a certain one, specify the ``--gpu <index>`` command line argument in the input field in RenderDoc. See also: :ref:`COMMAND_LINE_ARGUMENTS` and :ref:`AUTOMATIC_GPU_SELECTION`.

.. note::
    Set the executable to ``build\example-app\inexor-vulkan-renderer-example.exe``
    and the working directory to the repository root. The screenshots show an
    older layout; use these current paths.

.. figure:: ../../images/renderdoc/renderdoc-win-4.png
    :width: 800
    :alt: Launch settings filled with executable path, working directory, and GPU argument.

    Configure paths and optional command-line arguments before launching.

**STEP 5**: Click "Launch", then press ``F12`` in the running application to
capture a frame. A frame capture contains graphics commands and resource
state, not just a screenshot.

.. figure:: ../../images/renderdoc/renderdoc-win-5.png
    :width: 800
    :alt: Running example application launched under RenderDoc.

    Capture the frame that demonstrates the rendering problem.

**STEP 6**: Close the executable and inspect the captures in RenderDoc.

.. figure:: ../../images/renderdoc/renderdoc-win-6.png
    :width: 800
    :alt: RenderDoc capture view with event list, pipeline state, and texture output.

    Open the capture and compare draw events, attachments, and resource bindings.

On Linux, use the same Launch Application workflow with
``build/example-app/inexor-vulkan-renderer-example`` and the repository root
as the working directory.
