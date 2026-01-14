# component/system/tick/ArchetypeTickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/tick/ArchetypeTickingSystem.java`

## Types

### class `ArchetypeTickingSystem`

```java
abstract class ArchetypeTickingSystem extends TickingSystem<ECS_TYPE> implements QuerySystem<ECS_TYPE>
```

#### Fields

- `return false`
- `return false`

#### Methods / Constructors

- **method** `boolean isExplicitQuery()`  
  _public_
- **method** `boolean test(@Nonnull ComponentRegistry<ECS_TYPE> componentRegistry, @Nonnull Archetype<ECS_TYPE> archetype)`  
  _public_
- **ctor** `test(archetype)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ECS_TYPE> store)`  
  _public_
- **ctor** `tick(this, dt, systemIndex)`
- **method** `void tick(float paramFloat, @Nonnull ArchetypeChunk<ECS_TYPE> paramArchetypeChunk, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_

