# component/dependency/SystemTypeDependency.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/dependency/SystemTypeDependency.java`

## Types

### class `SystemTypeDependency`

```java
public class SystemTypeDependency extends ISystem<ECS_TYPE>> /* */ extends Dependency<ECS_TYPE> /* */
```

#### Fields

- `T> systemType`

#### Methods / Constructors

- **ctor** `addEdge(thisSystem, system, -this.priority)`
- **ctor** `addEdge(system, thisSystem, this.priority)`
- **method** `T> getSystemType()`
- **method** `void resolveGraphEdge(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull ISystem<ECS_TYPE> thisSystem, @Nonnull DependencyGraph<ECS_TYPE> graph)`  
  _public_
- **ctor** `super(order, priority)`
- **ctor** `super(order, priority)`
- **ctor** `switch(this.order)`
- **method** `public SystemTypeDependency(@Nonnull Order order, @Nonnull SystemType<ECS_TYPE, T> systemType)`
- **method** `public SystemTypeDependency(@Nonnull Order order, @Nonnull SystemType<ECS_TYPE, T> systemType, int priority)`
- **method** `public SystemTypeDependency(@Nonnull Order order, @Nonnull SystemType<ECS_TYPE, T> systemType, @Nonnull OrderPriority priority)`
- **ctor** `this(order, systemType, OrderPriority.NORMAL)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `void validate(@Nonnull ComponentRegistry<ECS_TYPE> registry)`  
  _public_

