`ContainerLifecycle` is a component that invokes methods of `IStartable`, `IUpdatable`, etc with Unity's built-in callbacks. `ContainerLifecycle` requires a specific container assigned.

This feature allows using the events of Unity's PlayerLoop from POCO classes.

If your case requires a specific Script Execution Order of `ContainerLifecycle`, you can create a class deriving from it and specify the order for it.

