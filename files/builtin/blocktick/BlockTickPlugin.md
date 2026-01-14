# builtin/blocktick/BlockTickPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blocktick/BlockTickPlugin.java`

## Types

### class `BlockTickPlugin`

```java
public class BlockTickPlugin extends JavaPlugin implements IBlockTickProvider
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockType> assetMap`
- `BlockChunk bc`
- `int blockId`
- `int blockIdx`
- `BlockType blockType`
- `ChunkColumn column`
- `int count`
- `return count`
- `int i`
- `return instance`
- `BlockTickPlugin instance`  
  _static_
- `BlockSection section`
- `Holder<ChunkStore> sectionHolder`

#### Methods / Constructors

- **method** `public BlockTickPlugin(@Nonnull JavaPluginInit init)`
- **method** `void discoverTickingBlocks(@Nonnull ChunkPreLoadProcessEvent event)`  
  _private_
- **method** `int discoverTickingBlocks(@Nonnull Holder<ChunkStore> holder, @Nonnull WorldChunk chunk)`  
  _public_
- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **ctor** `for(int blockIdx = 0; blockIdx < 32768; blockIdx++)`
- **method** `BlockTickPlugin get()`  
  _static_
- **ctor** `get(blockIdx)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockChunk()`
- **ctor** `getSectionHolders()`
- **method** `TickProcedure getTickProcedure(int blockId)`  
  _public_
- **ctor** `getTickProcedure()`
- **ctor** `markNeedsSaving()`
- **ctor** `registerGlobal(EventPriority.EARLY, ChunkPreLoadProcessEvent.class, this::discoverTickingBlocks)`
- **ctor** `setBlockTickProvider(this)`
- **ctor** `setTicking(blockIdx, true)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

