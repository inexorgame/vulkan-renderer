C++ Design Patterns
===================

The implementation uses a few concrete patterns:

* **RAII:** Vulkan wrappers own handles and release them during destruction.
  GPU completion must still precede destruction; see :doc:`raii`.
* **Builders:** graphics pipeline, graphics pass, descriptor, and barrier
  builders assemble multi-field Vulkan state with named operations.
* **Composition:** render modules group passes and pipelines without inheriting
  from a global application singleton.
* **Callbacks:** resource updates and pass recording are supplied as functions.
  Captured objects must outlive callback invocation.
* **Caches:** pipeline, descriptor-layout, and command-buffer caches reuse
  different kinds of state. Their keys and invalidation rules are not
  interchangeable.

See :doc:`dependency-injection` and :doc:`../general/rendergraph` for ownership
and execution examples.

- The most important introduction is this very famous book: Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides: Design Patterns: Elements of Reusable Object-Oriented Software, ISBN 978-0201633610.
- Check out `Refactoring Guru <https://refactoring.guru/design-patterns>`__ to learn more about `software design patterns <https://en.wikipedia.org/wiki/Software_design_pattern>`__.
- `Don't use the singleton pattern <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Ri-singleton>`__ as it makes thread safety and refactoring difficult.
- Use the `builder pattern <https://refactoring.guru/design-patterns/builder>`__ for composition of complicated data structures.
