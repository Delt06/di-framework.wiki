`DependencySource` is an enum specify where to get dependencies from (can select several source simultaneously).  
Source types:
- `Local` - search in the local GameObject.
- `Children` - search in the local GameObject and all its children.
- `Parent` - search in the local GameObject and all its parents.
- `Global` - search globally (via containers).