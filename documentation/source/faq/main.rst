Frequently Asked Questions
==========================

Please visit `inexor.org <https://inexor.org>`__ and join our `Discord server <https://discord.com/invite/acUW8k7>`__

- `What is Inexor?`_
- `Which platforms are supported?`_
- `What is the current state of the project?`_
- `How is Inexor organized?`_
- `How to contact us?`_
- `How to build?`_
- `What is Vulkan API?`_
- `Why is Vulkan API the future?`_
- `Can you explain Vulkan API in simple terms?`_
- `How difficult is development with Vulkan API?`_
- `Does my graphics card support Vulkan API?`_
- `Will you support other rendering APIs?`_
- `Is Vulkan API restricted to any operating system?`_
- `Which graphics cards do you use for testing the engine?`_
- `Why are CPU and GPU multithreading important?`_

What is Inexor?
---------------

.. image:: ../images/inexor-banner.svg
   :alt: Inexor vulkan-renderer banner.
   :width: 700px

Inexor is a MIT-licensed open-source project which develops a new 3D octree game engine by combining `modern C++ <https://awesomecpp.com/>`__ with Vulkan `Vulkan API 1.3 <https://www.khronos.org/vulkan/>`__.


**We have the following goals for the Inexor engine:**

- Combine `modern C++ <https://www.youtube.com/watch?v=TC9zhufV_Z8>`__ with `Vulkan API <https://www.khronos.org/vulkan/>`__.
- `Task-based parallelization <https://youtu.be/JpmK0zu4Mts?t=500>`__ using a `threadpool <https://community.khronos.org/t/opinions-on-using-threadpools-for-designing-a-vulkan-game-engine/105519>`__ and a `work stealing queue <https://stackoverflow.com/questions/2101789/implementation-of-a-work-stealing-queue-in-c-c>`__.
- `Generic rendering architecture <https://youtu.be/6NWfznwFnMs?t=1845>`__ using a `rendergraph <https://de.slideshare.net/DICEStudio/framegraph-extensible-rendering-architecture-in-frostbite>`__.
- Create a modern C++ Vulkan API codebase which can be used in production.
- Invent an advanced octree system similar to cube-engine, but with an arbitrary number of octree layers instead of only one.

**We use good software engineering practices:**

- `Design Patterns <https://refactoring.guru/>`__ in combination with Vulkan API.
- `Resource acquisition is initialization (RAII) Idiom <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii>`__ for resource management.
- `Continuous integration (CI) <https://en.wikipedia.org/wiki/Continuous_integration>`__ using `GitHub actions <https://github.com/features/actions>`__.
- Code design by strict compliance with the `C++ core guidelines <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines>`__ and `Scott Meyers books <https://www.oreilly.com/library/view/effective-modern-c/9781491908419/>`__.
- Use of the new `C++ standard library <https://en.cppreference.com/w/cpp/header>`__ (C++11, C++14, C++17, and C++20).
- Automatic `unit testing <https://github.com/google/googletest>`__ and `benchmarking <https://github.com/google/benchmark>`__.
- `Static code analysis <https://en.wikipedia.org/wiki/Static_program_analysis>`__ with `clang-tidy <https://clang.llvm.org/extra/clang-tidy/>`__, `clang scan-build <https://clang.llvm.org/docs/analyzer/user-docs/CommandLineUsage.html#scan-build>`__, `cppcheck <https://cppcheck.sourceforge.io/>`__, and `msvc code analysis <https://docs.microsoft.com/en-us/visualstudio/code-quality/?view=vs-2022>`__.
- Code documentation using `doxygen <https://www.doxygen.nl/index.html>`__.
- `Automatic code formatting <https://clang.llvm.org/docs/ClangFormat.html>`__ using `clang-format <https://clang.llvm.org/docs/ClangFormat.html>`__.

- `CMake <https://cmake.org/>`__ project setup.

You can find Vulkan example code online which follows the mantra "don't use this in production - it's tutorial code". Inexor disagrees with this as we believe that defeats its own purpose. If example code is not meant to be used in some other projects then there's something wrong with that example code. Many projects don't use a proper memory management library like `VMA <https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator>`__ or they do not abstract their code using `RAII <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii>`__, but use a lot of code duplication instead. Inexor is designed to be used in production. Bear in mind however that Inexor is also still far away from being a finished game engine.

How to build?
-------------

- See :ref:`GETTING_STARTED`

Which platforms are supported?
------------------------------

- See :ref:`SUPPORTED_PLATFORMS`

What is the current state of the project?
-----------------------------------------

We are still in very early development, but this project can already offer:

- A modern C++20 codebase with CMake setup.
- Stable builds for Windows and Linux using `Continuous Integration (CI) <https://en.wikipedia.org/wiki/Continuous_integration>`__.
- A `rendergraph <https://de.slideshare.net/DICEStudio/framegraph-extensible-rendering-architecture-in-frostbite>`__ in early development.
- `ImGui <https://github.com/ocornut/imgui>`__ integration.
- Console log and logfiles using `spdlog <https://github.com/gabime/spdlog>`__.
- An automatic gpu selection mechanism (if no preferred gpu is specified).
- `RAII <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii>`__ wrappers for various Vulkan resources.
- Extensive logging with `spdlog <https://github.com/gabime/spdlog>`_.
- Integration of `Vulkan Memory Allocator (VMA) <https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator>`__ and `volk meta-loader <https://github.com/zeux/volk>`__.

How is Inexor organized?
------------------------

- Inexor has no central authority.
- It's a headless collective which makes decisions through creative discussions.
- We are welcoming new contributors to our team.

How to contact us?
------------------

- Please visit `inexor.org <https://inexor.org>`__ and join our `Discord <https://discord.com/invite/acUW8k7>`__ server.

What is Vulkan API?
-------------------

.. image:: /images/vulkan.png
   :alt: Vulkan graphics API logo.

Inexor uses `Vulkan API <https://www.khronos.org/vulkan/>`__ as rendering backend. Vulkan is a new, multi platform low level API (`application programming interface <https://en.wikipedia.org/wiki/Application_programming_interface>`__) for high-performance graphics programming and computing. It is the successor to `OpenGL <https://en.wikipedia.org/wiki/OpenGL>`__, and it is important to state that is is very different from it. Vulkan is not just a new version of OpenGL or an extension of it. Instead, Vulkan is a very low level API which allows for much deeper control over the graphics card and the driver, like `DirectX 12 <https://en.wikipedia.org/wiki/DirectX>`__ or Apple's `Metal <https://en.wikipedia.org/wiki/Metal_(API)>`__. Unlike OpenGL, Vulkan API is build in a way it fits the architecture of modern graphics cards. This offers `better performance <https://stackoverflow.com/questions/56766983/what-can-vulkan-do-specifically-that-opengl-4-6-cannot>`__ due to reduction of overhead and driver guesswork during runtime. This results in higher frame rate, more predictable CPU workload and a lower memory usage. The most important benefit of Vulkan is the fact that it allows for `multithreaded rendering <https://stackoverflow.com/questions/11097170/multithreaded-rendering-on-opengl>`__, which is not possible in OpenGL at all. In general, Vulkan does a lot of work during the initialization of the application but therefore reduces work during rendering. Since Vulkan is much more explicit in terms of code, it foces you to think about the structure and architecture of your code. Both Vulkan and OpenGL are being developed by the `Khronos Group <https://www.khronos.org/>`__. Vulkan is being developed through an `unprecedented collaboration <https://www.khronos.org/members/list>`__ of major industry-leading companies (Google, Intel, AMD, NVIDIA, Sony, Samsung, Huawei, Qualcomm, Valve Software and many more). Vulkan is the only multi platform low level graphics API.

Why is Vulkan API the future?
-----------------------------

**Performance**

- Lower and more predictable CPU load which results in `better performance <https://stackoverflow.com/questions/56766983/what-can-vulkan-do-specifically-that-opengl-4-6-cannot>`__ and a reduction of driver guesswork.
- Vulkan API is asynchronous and encourages `multithreaded rendering <https://www.reddit.com/r/vulkan/comments/52aodq/multithreading_in_vulkan_where_should_i_start/>`__. This is not possible with OpenGL!
- The low level API design of Vulkan allows for advanced optimizations such as `rendergraphs <https://de.slideshare.net/DICEStudio/framegraph-extensible-rendering-architecture-in-frostbite>`__ for generic rendering architectures.
- It also wants you to use the GPU asynchronously, sometimes referred to as GPU multithreading.
- Vulkan allows the use of multiple GPUs, even if they are not physically linked via crossfire bridge.
- The reduction of CPU workload and it's improved predictability can enforce the GPU to be the limiting factor of performance, as it should be.

**Memory Efficiency**

- Vulkan gives much deeper control and better interfaces over graphics and system memory.
- Vulkan API enforces memory management to be done by the application rather than the driver.
- Since the application knows best about the importance of every resource it uses, Vulkan API allows for a better memory usage.

**Architecture**

- Unlike OpenGL, Vulkan fits the design of modern GPUs as it is not just one single `state machine <https://stackoverflow.com/questions/31282678/what-is-the-opengl-state-machine>`__. This means Vulkan API was designed from the beginning to match the architecture of modern graphics cards. OpenGL however still matches the design of graphics cards from the time it was invented in the 1990s.
- Vulkan is a fresh start, whereas OpenGL contains a myriad of hacks to support very rare use cases.
- Vulkan has `layers <https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#extendingvulkan-layers>`__ and `extensions <https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html#extendingvulkan-extensions>`__ as part of its design. You can check for supported GPU plugins on the target machine and enable them as needed.
- Vulkan API itself is completely platform agnostic.
- Available on a variety of platforms: Windows, Linux, mobile devices and much more.
- The `ending of the OpenGL era <https://www.reddit.com/r/opengl/comments/b44tyu/apple_is_deprecating_opengl/>`__ has begun.
- Vulkan is being developed through an `unprecedented collaboration <https://www.khronos.org/members/list>`__ of major industry-leading companies. It is not being developed by one company only (like Microsoft's DirectX for example).
- As Vulkan's motto states, it really is `industry-forged`.

**Consistency and Standardization**

- Vulkan precompiles shaders to a `standardized bytecode format <https://en.wikipedia.org/wiki/Standard_Portable_Intermediate_Representation>`__ called `SPIR-V <https://www.khronos.org/spir/>`__. This also reduces driver guesswork during runtime.
- The explicit design of Vulkan gives much deeper control and avoids driver guesswork and undefined behavior of graphics drivers.

**Debugging Tools**

- `Validation layers <https://github.com/KhronosGroup/Vulkan-ValidationLayers>`__ and diagnostics can be independently activated during development, allowing better error handling and debugging compared with OpenGL or DirectX.
- Upon release builds, the validation layers can be turned off easily.
- Vulkan API applications can be debugged with `RenderDoc <https://renderdoc.org/>`__.
- The `Vulkan specification <https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html>`__ is very easy to read and it is the central guideline for how to use the API.

**Open Source**

- Vulkan API and some Vulkan graphics card drivers are `open source <https://en.wikipedia.org/wiki/Open_source>`__.

Can you explain Vulkan API in simple terms?
-------------------------------------------

- Vulkan API gives programmers much deeper control over the gamer's hardware.
- If applied correctly, Vulkan can result in a significant performance boost.
- The API encourages the programmers to think in detail about graphics cards and their game engine.
- It offers advanced optimization techniques which can result in a lower RAM and video memory usage.
- Using Vulkan can yield in lower and more predictable CPU usage.
- Vulkan allows programmers to make more effective use of multiple CPU cores.

Why are CPU and GPU multithreading important?
---------------------------------------------

Modern engines need to keep both the CPU and the GPU busy.

- On the CPU side, task-based multithreading helps distribute simulation, culling, animation, streaming, and other preparation work across multiple cores.
- On the GPU side, Vulkan allows command buffers to be recorded in parallel and lets graphics, compute, and transfer work overlap when the hardware supports it.
- Together, this reduces idle time, improves throughput, and makes frame times more predictable.

For a more detailed overview of engine parallelization, see :ref:`ENGINE_PARALLELIZATION_STRATEGY`.

How difficult is development with Vulkan API?
---------------------------------------------

- See also: :ref:`HELPFUL_LINKS`
- This API does a lot of initialization during the loading phase of the application.
- The key to success is a good abstraction of Vulkan API based on the needs of the application/game.
- Vulkan is a C-style API. In simplified terms you fill out structures which start with ``Vk..`` and submit them together with other parameters to ``vk...`` functions. That's it. No complex interfaces.
- Vulkan API has a `very good documentation <https://www.khronos.org/registry/vulkan/specs/1.1-extensions/html/vkspec.html>`__.
- The challenges of Vulkan game/engine development boil down to basic programming challenges: abstraction, resource management and parallelization.

Does my graphics card support Vulkan API?
-----------------------------------------

- You can look up your graphics card in the `Vulkan hardware database <https://vulkan.gpuinfo.org/>`__ by `Sascha Willems <https://www.saschawillems.de/>`__.
- Every new graphics card which is coming out these days supports Vulkan API.

Will you support other rendering APIs?
--------------------------------------

- No, because testing for Vulkan already takes a lot of time and there is no sense in supporting deprecated technology.
- Some studios like id-software also `dropped OpenGL entirely <https://youtu.be/0R23npUCCnw?t=252>`__.
- Vulkan API is the only low level multi platform graphics and compute API.

Is Vulkan API restricted to any operating system?
-------------------------------------------------
The Vulkan API itself is completely platform-agnostic. This means that Vulkan does not have any internal knowledge of operating systems and there is no operating system that is inherently linked with it. Every interaction with an operating system, like rendering into a window, is enabled by some platform-specific extensions. This is unlike other low-level APIs like for example DirectX 12, which is build for Microsoft Windows and Xbox.

Which graphics cards do you use for testing the engine?
-------------------------------------------------------
We continuously test the game engine using the following graphics cards: ``NVIDIA GeForce RTX 3090``, ``AMD Radeon RX 7900 XTX``, and ``Intel Arc A770``. We also test on ``AMD Ryzen 9 7950X`` integrated graphics. Furthermore, we test on ``NVIDIA GeForce GTX 950M`` as an older setup. Early versions of the engine were developed on an ``NVIDIA GeForce GTX 660M``, but because this does not support Vulkan 1.3, we will no longer use this.
