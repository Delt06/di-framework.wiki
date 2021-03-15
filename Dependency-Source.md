`DependencySource` is an enum specify where to get dependencies from (can select several source simultaneously).  
Source types:
- `Local` - search in the local GameObject.
- `Children` - search in the GameObject of the [Resolver](./Resolver) and all its children.
- `Parent` - search in the GameObject of the [Resolver](./Resolver) and all its parents.
- `Global` - search globally (via containers).

The priority of dependency resolution is as in the list above (from highest to lowest).