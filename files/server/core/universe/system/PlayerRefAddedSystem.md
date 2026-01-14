# server/core/universe/system/PlayerRefAddedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/system/PlayerRefAddedSystem.java`

## Types

### class `PlayerRefAddedSystem`

```java
public class PlayerRefAddedSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`

#### Methods / Constructors

- **ctor** `addedToStore(ref)`
- **ctor** `firstSet()`
- **ctor** `getComponent(ref, this.playerRefComponentType)`
- **ctor** `getComponent(ref, this.playerRefComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public PlayerRefAddedSystem(@Nonnull ComponentType<EntityStore, PlayerRef> playerRefComponentType)`
- **ctor** `trackPlayerRef(playerRefComponent)`
- **ctor** `untrackPlayerRef(playerRefComponent)`

