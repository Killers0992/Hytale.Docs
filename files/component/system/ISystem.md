# component/system/ISystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/ISystem.java`

## Types

### interface `ISystem`

```java
public interface ISystem
```

#### Fields

- `ISystem[] EMPTY_ARRAY`  
  _final_
- `DependencyGraph<ECS_TYPE> graph`
- `return null`

#### Methods / Constructors

- **method** `void calculateOrder(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull ISystem<ECS_TYPE>[] sortedSystems, int systemSize)`
- **ctor** `emptySet()`
- **method** `Set<Dependency<ECS_TYPE>> getDependencies()`  
  _default_
- **method** `SystemGroup<ECS_TYPE> getGroup()`  
  _default_
- **method** `void onSystemRegistered()`  
  _default_
- **method** `void onSystemUnregistered()`  
  _default_
- **ctor** `resolveEdges(registry)`

