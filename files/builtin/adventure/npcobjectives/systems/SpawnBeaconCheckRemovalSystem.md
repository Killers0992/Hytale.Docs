# builtin/adventure/npcobjectives/systems/SpawnBeaconCheckRemovalSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/systems/SpawnBeaconCheckRemovalSystem.java`

## Types

### class `SpawnBeaconCheckRemovalSystem`

```java
public class SpawnBeaconCheckRemovalSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `UUID objectiveUUID`
- `LegacySpawnBeaconEntity spawnBeaconComponent`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getObjectiveUUID()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `remove()`

