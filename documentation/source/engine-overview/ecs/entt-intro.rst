EnTT Integration
================

The current source tree does not integrate EnTT or expose an entity registry,
component storage, or ECS system scheduler. EnTT is not requested by the
current CMake dependency setup.

Current Scene Ownership
------------------------

The example owns octree roots in a vector of shared ``Cube`` objects. The
camera, input handler, and render modules are ordinary C++ objects with
explicit lifetimes. The render graph coordinates rendering resources, not
gameplay entities.

An ECS integration would need to define entity identity, component ownership,
update order, and the conversion from simulation state to renderer inputs.
Keep GPU-resource lifetime separate from entity lifetime: deleting an entity
cannot immediately destroy resources used by an in-flight frame.

For the implemented ownership model, see :doc:`../cpp/dependency-injection`
and :doc:`../general/rendergraph`. Do not treat this page as an EnTT usage API.
