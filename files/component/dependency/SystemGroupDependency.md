# component/dependency/SystemGroupDependency.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/dependency/SystemGroupDependency.java`

## Types

### class `SystemGroupDependency`

```java
public class SystemGroupDependency extends Dependency<ECS_TYPE> /* */
```

#### Fields

- `SystemGroup<ECS_TYPE> group`  
  _final_

#### Methods / Constructors

- **ctor** `addEdge(thisSystem, system, -this.priority)`
- **ctor** `addEdge(system, thisSystem, this.priority)`
- **method** `SystemGroup<ECS_TYPE> getGroup()`  
  _public_
- **method** `void resolveGraphEdge(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull ISystem<ECS_TYPE> thisSystem, @Nonnull DependencyGraph<ECS_TYPE> graph)`  
  _public_
- **ctor** `super(order, priority)`
- **ctor** `super(order, priority)`
- **ctor** `switch(this.order)`
- **method** `public SystemGroupDependency(@Nonnull Order order, @Nonnull SystemGroup<ECS_TYPE> group)`
- **method** `public SystemGroupDependency(@Nonnull Order order, @Nonnull SystemGroup<ECS_TYPE> group, int priority)`
- **method** `public SystemGroupDependency(@Nonnull Order order, @Nonnull SystemGroup<ECS_TYPE> group, @Nonnull OrderPriority priority)`
- **ctor** `this(order, group, OrderPriority.NORMAL)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `void validate(@Nonnull ComponentRegistry<ECS_TYPE> registry)`  
  _public_

