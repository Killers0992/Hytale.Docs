# server/core/modules/entity/EntityModule$LegacyEntityRefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/EntityModule$LegacyEntityRefSystem.java`

## Types

### class `LegacyEntityRefSystem`

```java
public class LegacyEntityRefSystem extends Entity> /* */ extends RefSystem<EntityStore> /* */
```

#### Fields

- `T> componentType`
- `Entity entity`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public LegacyEntityRefSystem(ComponentType<EntityStore, T> componentType)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setReference(ref)`
- **method** `String toString()`  
  _public_

