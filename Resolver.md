`Resolver` is a component that injects all the dependencies into its child components.
You can specify where to get the dependencies from via the [`DependencySource`](./Dependency-Source) setting.

Resolver follows the [injection rules](./Injection-Rules).

## Editor
Resolver has a custom editor, allowing to see all the dependencies it will be able (or not) to resolve:  
![Resolver Inspector](https://github.com/Delt06/di-framework/blob/master/Screenshots/resolver_inspector.jpg)

By default, Resolvers have negative execution order. This setting ensures injection takes place before `Awake` methods of MonoBehaviours. If needed, the execution order can be changed in the `Project Settings/Script Execution Order` menu.