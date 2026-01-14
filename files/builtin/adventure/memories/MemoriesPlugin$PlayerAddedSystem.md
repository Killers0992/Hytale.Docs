# builtin/adventure/memories/MemoriesPlugin$PlayerAddedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/MemoriesPlugin$PlayerAddedSystem.java`

## Types

### class `PlayerAddedSystem`

```java
public class PlayerAddedSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `boolean isFeatureUnlockedByPlayer`
- `Player playerComponent`
- `PacketHandler playerConnection`
- `PlayerMemories playerMemoriesComponent`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPacketHandler()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public PlayerAddedSystem()`

