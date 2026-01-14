# server/core/modules/entity/EntityModule$LegacyTransformSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/EntityModule$LegacyTransformSystem.java`

## Types

### class `LegacyTransformSystem`

```java
public class LegacyTransformSystem extends EntityModule.MigrationSystem /* */
```

#### Fields

- `Entity entity`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `firstSet()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntity(holder)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `requireNonNull(transformComponent)`
- **ctor** `setTransformComponent(transformComponent)`

