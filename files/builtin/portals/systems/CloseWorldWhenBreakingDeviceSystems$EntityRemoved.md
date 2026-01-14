# builtin/portals/systems/CloseWorldWhenBreakingDeviceSystems$EntityRemoved.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/CloseWorldWhenBreakingDeviceSystems$EntityRemoved.java`

## Types

### class `EntityRemoved`

```java
public class EntityRemoved extends RefSystem<ChunkStore> /* */
```

#### Fields

- `PortalDevice device`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `maybeCloseFragmentWorld(device)`
- **method** `void onEntityAdded(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

