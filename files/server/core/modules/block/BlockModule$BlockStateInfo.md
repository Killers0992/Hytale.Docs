# server/core/modules/block/BlockModule$BlockStateInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/block/BlockModule$BlockStateInfo.java`

## Types

### class `BlockStateInfo`

```java
public class BlockStateInfo implements Component<ChunkStore> /* */
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> chunkRef`  
  _final_
- `int index`  
  _final_

#### Methods / Constructors

- **method** `public BlockStateInfo(int index, @Nonnull Ref<ChunkStore> chunkRef)`
- **method** `new BlockStateInfo(this.index, this.chunkRef)`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `getBlockStateInfoComponentType()`
- **method** `Ref<ChunkStore> getChunkRef()`  
  _public_
- **method** `BlockStateInfo> getComponentType()`
- **method** `int getIndex()`  
  _public_
- **method** `void markNeedsSaving()`  
  _public_
- **ctor** `markNeedsSaving()`
- **ctor** `requireNonNull(chunkRef)`

