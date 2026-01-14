# component/dependency/RootDependency.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/dependency/RootDependency.java`

## Types

### class `RootDependency`

```java
public class RootDependency extends Dependency<ECS_TYPE> /* */
```

#### Fields

- `RootDependency<?> FIRST`  
  _final_
- `Set<Dependency<?>> FIRST_SET`  
  _final_
- `RootDependency<?> LAST`  
  _final_
- `Set<Dependency<?>> LAST_SET`  
  _final_

#### Methods / Constructors

- **ctor** `addEdgeFromRoot(thisSystem, this.priority)`
- **method** `RootDependency<ECS_TYPE> first()`
- **method** `Set<Dependency<ECS_TYPE>> firstSet()`
- **method** `RootDependency<ECS_TYPE> last()`
- **method** `Set<Dependency<ECS_TYPE>> lastSet()`
- **ctor** `of(FIRST)`
- **ctor** `of(LAST)`
- **method** `void resolveGraphEdge(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull ISystem<ECS_TYPE> thisSystem, @Nonnull DependencyGraph<ECS_TYPE> graph)`  
  _public_
- **method** `new RootDependency(OrderPriority.CLOSEST)`
- **method** `new RootDependency(OrderPriority.FURTHEST)`
- **method** `public RootDependency(int priority)`
- **method** `public RootDependency(@Nonnull OrderPriority priority)`
- **ctor** `super(Order.AFTER, priority)`
- **ctor** `super(Order.AFTER, priority)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `new UnsupportedOperationException("RootDependency can't have Order.BEFORE!")`
- **method** `void validate(@Nonnull ComponentRegistry<ECS_TYPE> registry)`  
  _public_

