Memory Allocators in C++
========================

The CPU-side
:cpp:class:`inexor::vulkan_renderer::tools::allocators::PoolAllocator`
reserves a fixed number of same-sized object slots. A free list selects the
next slot; ``allocate(args...)`` constructs an object in place, and
``deallocate(pointer)`` destroys it and returns the slot.

Usage and Limits
----------------

.. code-block:: cpp

   inexor::vulkan_renderer::tools::allocators::PoolAllocator<int> pool(16);
   int *value = pool.allocate(42);
   pool.deallocate(value);

The capacity must be nonzero. Exhaustion throws instead of growing the pool.
If construction throws, the slot is returned to the free list.
Every live allocation must be explicitly deallocated before pool destruction;
the destructor reports outstanding allocations by throwing.
Avoid letting this happen during exception unwinding.

Only pass live pointers from the same pool to ``deallocate``. Internal locking
protects allocation/deallocation; it does not make access to the constructed
objects thread-safe. The pool is non-copyable and non-movable.

Tests in ``tests/allocators/pool_allocator_tests.cpp`` cover this component.
GPU memory is a separate concern handled by :doc:`../vulkan-cpp/vma`.
