# server/core/universe/world/worldgen/GeneratedBlockStateChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/GeneratedBlockStateChunk.java`

## Types

### class `GeneratedBlockStateChunk`

```java
public class GeneratedBlockStateChunk
```

#### Fields

- `BlockState blockState`
- `int index`
- `Int2ObjectMap<Holder<ChunkStore>> mapping`  
  _final_

#### Methods / Constructors

- **ctor** `getBlockState(state)`
- **method** `Holder<ChunkStore> getState(int x, int y, int z)`  
  _public_
- **ctor** `if(state == null)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `put(index, state)`
- **ctor** `remove(index)`
- **method** `void setState(int x, int y, int z, @Nullable Holder<ChunkStore> state)`  
  _public_
- **method** `BlockComponentChunk toBlockComponentChunk()`  
  _public_

