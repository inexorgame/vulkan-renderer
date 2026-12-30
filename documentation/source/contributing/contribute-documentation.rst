Contribute Documentation
========================

Prerequisites
-------------

Use Python 3.13, pip, and Doxygen 1.18 or newer. CMake 3.25 or newer is optional.
No GPU, Vulkan SDK, or C++ compiler is needed for a documentation-only build.
The Python dependencies are pinned in ``documentation/requirements.txt``;
CI and Read the Docs use that same file and Python version.

If CMake reports ``DOXYGEN_EXECUTABLE`` as missing, check ``doxygen --version``.
CMake also rejects versions older than 1.18. If you have multiple versions,
put the desired one first on ``PATH`` or enable **Advanced** in CMake GUI
and set ``DOXYGEN_EXECUTABLE`` to the full path of the executable.

Build and Preview
-----------------

From the repository root, create an isolated environment.

Windows (PowerShell):

.. code-block:: powershell

   python -m venv .venv-docs
   .\.venv-docs\Scripts\python.exe -m pip install -r documentation\requirements.txt
   .\.venv-docs\Scripts\python.exe -m sphinx -W --keep-going -b html documentation\source build\docs\html
   Start-Process .\build\docs\html\index.html

Linux:

.. code-block:: bash

   python3.13 -m venv .venv-docs
   .venv-docs/bin/python -m pip install -r documentation/requirements.txt
   .venv-docs/bin/python -m sphinx -W --keep-going -b html documentation/source build/docs/html
   xdg-open build/docs/html/index.html

Run each command only after the preceding command succeeds. A successful
strict build exits with status 0 and prints ``build succeeded``.
Add ``-E -a`` when validating configuration or dependency updates so cached
documents cannot hide warnings.

Alternatively, let CMake create and install the Python environment:

.. code-block:: console

   cmake -S documentation -B build/docs
   cmake --build build/docs --target inexor-vulkan-renderer-documentation
   cmake --build build/docs --target inexor-vulkan-renderer-documentation-linkcheck

HTML is written to ``build/docs/html`` and linkcheck reports to
``build/docs/linkcheck``. The HTML target intentionally performs a clean build.
Do not run documentation builds concurrently in the same checkout: generated
API and chart sources are shared.

Checking Links
--------------

Use the same interpreter as the HTML build:

.. code-block:: powershell

   .\.venv-docs\Scripts\python.exe -m sphinx -W --keep-going -b linkcheck documentation\source build\docs\linkcheck

.. code-block:: bash

   .venv-docs/bin/python -m sphinx -W --keep-going -b linkcheck documentation/source build/docs/linkcheck

Read ``output.txt`` and ``output.json`` in the linkcheck directory. CI fails
on broken links and uploads these reports even on failure. Retry transient
network failures; do not disable certificate verification or mask the exit
status. Any unavoidable exclusion must be narrow and explain why it exists.

Writing Guidelines
------------------

* Put handwritten pages under ``documentation/source`` and add them to the
  nearest ``toctree``. Keep procedures short and link to background material.
* Use ``=`` under page titles, ``-`` under sections, and ``~`` under subsections.
  Match the underline length to the heading.
* Use ``:doc:`` for pages and ``:ref:`` for explicitly labelled sections.
  Prefer these to hard-coded hosted documentation URLs.
* Link implementation names with fully qualified ``:cpp:class:`` or
  ``:cpp:func:`` roles. The generated API is the reference for signatures.
* Use ``code-block`` with the actual language. Keep copyable commands free of
  shell prompts and state their working directory, prerequisites, and expected
  result.
* Use ``literalinclude`` for small, relevant source excerpts that should track
  code changes. Avoid copying whole implementations into prose.
* Use ``figure`` with descriptive ``:alt:`` text and a caption. Explain results
  in text as well as screenshots. Check a narrow viewport and keyboard
  navigation before publishing.
* Distinguish implemented behavior from proposals. A planned feature page
  should explain current limitations and extension points, not promise a date.

Generated Content
-----------------

Do not edit or commit ``source/exhale-generated``, ``source/auto-generated``,
or ``documentation/doxygen-output``. Exhale/Doxygen generate the public C++
reference from headers; the chart helper generates the octree comparisons.
Change header comments or the relevant generator instead.

The displayed engine version is read from the root CMake version constants.
When changing dependencies, update their pins together and run both a clean
strict HTML build and linkcheck. Record failures as failures, including
external service restrictions, rather than claiming an unverified pass.
