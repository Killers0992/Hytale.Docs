# server/core/modules/entity/EntityModule$LegacyUUIDSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/EntityModule$LegacyUUIDSystem.java`

## Types

### class `LegacyUUIDSystem`

```java
public class LegacyUUIDSystem extends EntityModule.MigrationSystem /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Entity entity`
- `UUID legacyUuid`
- `UUIDComponent uuid`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntity(holder)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `if(uuid == null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

