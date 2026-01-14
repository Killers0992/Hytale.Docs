# component/dependency/Dependency.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/dependency/Dependency.java`

## Types

### class `Dependency`

```java
abstract class Dependency
```

#### Fields

- `Order order`  
  _final_
- `int priority`  
  _final_

#### Methods / Constructors

- **method** `public Dependency(@Nonnull Order order, int priority)`
- **method** `public Dependency(@Nonnull Order order, @Nonnull OrderPriority priority)`
- **method** `Order getOrder()`  
  _public_
- **method** `int getPriority()`  
  _public_
- **ctor** `getValue()`
- **method** `void resolveGraphEdge(@Nonnull ComponentRegistry<ECS_TYPE> paramComponentRegistry, @Nonnull ISystem<ECS_TYPE> paramISystem, @Nonnull DependencyGraph<ECS_TYPE> paramDependencyGraph)`  
  _abstract_
- **method** `String toString()`  
  _public_
- **method** `void validate(@Nonnull ComponentRegistry<ECS_TYPE> paramComponentRegistry)`  
  _abstract_

