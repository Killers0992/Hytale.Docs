# builtin/portals/ui/PortalDevicePageSupplier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/ui/PortalDevicePageSupplier.java`

## Types

### class `PortalDevicePageSupplier`

```java
public class PortalDevicePageSupplier implements OpenCustomUIInteraction.CustomPageSupplier /* */
```

#### Fields

- `Ref<ChunkStore> blockRef`
- `BlockType blockState`
- `BlockType blockType`
- `ChunkStore chunkStore`
- `BuilderCodec<PortalDevicePageSupplier> CODEC`  
  _final_
- `PortalDeviceConfig config`  
  _private_
- `World destinationWorld`
- `PortalDevice existingDevice`
- `return false`
- `ItemStack inHand`
- `return null`
- `return null`
- `return null`
- `return null`
- `BlockType onBlock`
- `Player playerComponent`
- `PortalWorld portalWorld`
- `Store<EntityStore> store`
- `BlockPosition targetBlock`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `exists()`
- **ctor** `getBlockEntity(world, targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getBlockForState(blockType, blockStateKey)`
- **ctor** `getBlockType(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getChunkStore()`
- **ctor** `getDestinationWorld()`
- **ctor** `getItemInHand()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getWorld()`
- **ctor** `if(blockState == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(existingDevice == null || destinationWorld == null)`
- **method** `boolean isPortalWorldValid(@Nullable World world)`  
  _static_
- **method** `new PortalDeviceActivePage(playerRef, this.config, blockRef)`
- **method** `new PortalDeviceSummonPage(playerRef, this.config, blockRef, inHand)`
- **method** `CustomUIPage tryCreate(Ref<EntityStore> ref, ComponentAccessor<EntityStore> store, PlayerRef playerRef, InteractionContext context)`  
  _public_

