# builtin/portals/systems/PortalInvalidDestinationSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/PortalInvalidDestinationSystem.java`

## Types

### class `PortalInvalidDestinationSystem`

```java
public class PortalInvalidDestinationSystem extends RefSystem<ChunkStore>
```

#### Fields

- `BlockModule.BlockStateInfo blockStateInfo`
- `BlockModule.BlockStateInfo blockStateInfo`
- `BlockType blockType`
- `Ref<ChunkStore> chunkRef`
- `PortalDeviceConfig config`
- `World destinationWorld`
- `UUID destinationWorldUuid`
- `AndQuery<ChunkStore> entityQuery`
- `int index`
- `BlockType offState`
- `World originWorld`
- `PortalDevice portalDevice`
- `PortalDevice portalDevice`
- `Store<ChunkStore> store`
- `Store<ChunkStore> store`
- `WorldChunk worldChunk`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `getBlockType(x, y, z)`
- **ctor** `getChunkRef()`
- **ctor** `getConfig()`
- **ctor** `getDestinationWorld()`
- **ctor** `getIndex()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `if(destinationWorld == null)`
- **ctor** `if(offState == null)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void turnOffPortalBlock(World world, PortalDevice portalDevice, BlockModule.BlockStateInfo blockStateInfo)`  
  _static_
- **method** `void turnOffPortalsInWorld(World originWorld, World destinationWorld)`  
  _static_
- **ctor** `xFromBlockInColumn(index)`
- **ctor** `yFromBlockInColumn(index)`
- **ctor** `zFromBlockInColumn(index)`

