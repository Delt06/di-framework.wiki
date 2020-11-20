`Resolver` is a component that injects all the dependencies into its child components.
You can specify where to get the dependencies via the [`DependencySource`](./Dependency-Source) setting.

Resolver injects through all the methods named `Construct`. However, there is a restriction on parameters it may have:
- Parameters should be reference types.
- Parameters should not be neither `out`, `ref`, not `in`.

Resolver has a custom editor, allowing to see all the dependencies it will be able (or not) to resolve.