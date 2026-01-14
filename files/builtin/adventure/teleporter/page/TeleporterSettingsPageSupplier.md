# builtin/adventure/teleporter/page/TeleporterSettingsPageSupplier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/teleporter/page/TeleporterSettingsPageSupplier.java`

## Types

### class `TeleporterSettingsPageSupplier`

```java
public class TeleporterSettingsPageSupplier implements OpenCustomUIInteraction.CustomPageSupplier /* */
```

#### Fields

- `String activeState`  
  _private_
- `BlockComponentChunk blockComponentChunk`
- `int blockIndex`
- `Ref<ChunkStore> blockRef`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `BuilderCodec<TeleporterSettingsPageSupplier> CODEC`  
  _final_
- `boolean create`  
  _private_
- `Holder<ChunkStore> holder`
- `TeleporterSettingsPage.Mode mode`  
  _private_
- `return null`
- `return null`
- `return null`
- `Store<EntityStore> store`
- `BlockPosition targetBlock`
- `World world`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `build()`
- **ctor** `getChunkStore()`
- **ctor** `getEntityReference(blockIndex)`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getWorld()`
- **ctor** `indexBlockInColumn(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `newHolder()`
- **method** `new TeleporterSettingsPage(playerRef, blockRef, this.mode, this.activeState)`
- **method** `CustomUIPage tryCreate(@Nonnull Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor, @Nonnull PlayerRef playerRef, @Nonnull InteractionContext context)`  
  _public_

