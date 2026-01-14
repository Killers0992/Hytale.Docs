# server/spawning/blockstates/SpawnMarkerBlockStateSystems$SpawnMarkerAddedFromExternal.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockStateSystems$SpawnMarkerAddedFromExternal.java`

## Types

### class `SpawnMarkerAddedFromExternal`

```java
public class SpawnMarkerAddedFromExternal extends RefSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `public SpawnMarkerAddedFromExternal(ComponentType<EntityStore, SpawnMarkerBlockReference> componentType)`

