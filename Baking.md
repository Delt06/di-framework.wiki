**CAUTION: EXPERIMENTAL FEATURE**

Sometimes it may be possible to improve performance by baking reflection that the framework relies on. In Unity's top menu, select `DI/Baking/Bake` to bake DI data. The result of a bake is a C# class that defines calls to `Construct` methods of all detected injectable types. 

Advantages:
- Possibly higher performance due to avoidance of reflection
- No problems with [code stripping](./Code-Stripping) (because `Construct` methods become used by the DI data class)

Disadvantages:
- The need to frequently rebake DI data, which requires recompilation