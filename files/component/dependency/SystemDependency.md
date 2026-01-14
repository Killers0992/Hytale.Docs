# component/dependency/SystemDependency.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/dependency/SystemDependency.java`

## Types

### class `SystemDependency`

```java
public class SystemDependency extends ISystem<ECS_TYPE>> /* */ extends Dependency<ECS_TYPE> /* */
```

#### Fields

- `Class<T> systemClass`  
  _final_

#### Methods / Constructors

- **ctor** `addEdge(thisSystem, system, -this.priority)`
- **ctor** `addEdge(system, thisSystem, this.priority)`
- **method** `Class<T> getSystemClass()`  
  _public_
- **method** `void resolveGraphEdge(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull ISystem<ECS_TYPE> thisSystem, @Nonnull DependencyGraph<ECS_TYPE> graph)`  
  _public_
- **ctor** `super(order, priority)`
- **ctor** `super(order, priority)`
- **ctor** `switch(this.order)`
- **method** `public SystemDependency(@Nonnull Order order, @Nonnull Class<T> systemClass)`
- **method** `public SystemDependency(@Nonnull Order order, @Nonnull Class<T> systemClass, int priority)`
- **method** `public SystemDependency(@Nonnull Order order, @Nonnull Class<T> systemClass, @Nonnull OrderPriority priority)`
- **ctor** `this(order, systemClass, OrderPriority.NORMAL)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `void validate(@Nonnull ComponentRegistry<ECS_TYPE> registry)`  
  _public_

