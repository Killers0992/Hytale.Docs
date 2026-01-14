# server/core/universe/world/worldgen/GeneratedChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/GeneratedChunk.java`

## Types

### class `GeneratedChunk`

```java
public class GeneratedChunk
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `BlockComponentChunk blockComponentChunk`
- `EntityChunk entityChunk`
- `GeneratedBlockChunk generatedBlockChunk`  
  _final_
- `GeneratedBlockStateChunk generatedBlockStateChunk`  
  _final_
- `GeneratedEntityChunk generatedEntityChunk`  
  _final_
- `Holder<ChunkStore> holder`
- `return holder`
- `int i`
- `Holder<ChunkStore>[] sections`  
  _final_
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **method** `public GeneratedChunk()`
- **method** `public GeneratedChunk(GeneratedBlockChunk generatedBlockChunk, GeneratedBlockStateChunk generatedBlockStateChunk, GeneratedEntityChunk generatedEntityChunk, Holder<ChunkStore>[] sections)`
- **method** `GeneratedBlockChunk getBlockChunk()`  
  _public_
- **method** `GeneratedBlockStateChunk getBlockStateChunk()`  
  _public_
- **method** `GeneratedEntityChunk getEntityChunk()`  
  _public_
- **method** `Holder<ChunkStore>[] getSections()`  
  _public_
- **method** `Holder<ChunkStore>[] makeSections()`  
  _static_
- **ctor** `newHolder()`
- **ctor** `toBlockChunk(this.sections)`
- **ctor** `toBlockComponentChunk()`
- **ctor** `toEntityChunk()`
- **ctor** `toHolder()`
- **method** `Holder<ChunkStore> toHolder(World world)`  
  _public_
- **method** `Holder<ChunkStore> toWorldChunk(World world)`  
  _public_
- **method** `return toWorldChunk(world)`

