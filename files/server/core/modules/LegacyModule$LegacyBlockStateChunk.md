# server/core/modules/LegacyModule$LegacyBlockStateChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/LegacyModule$LegacyBlockStateChunk.java`

## Types

### class `LegacyBlockStateChunk`

```java
class LegacyBlockStateChunk implements Component<ChunkStore> /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `BuilderCodec<LegacyBlockStateChunk> CODEC`  
  _final_
- `Holder<ChunkStore>[] holders`  
  _public_
- `int i`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `for(int i = 0; i < this.holders.length; i++)`
- **method** `public LegacyBlockStateChunk()`
- **method** `public LegacyBlockStateChunk(Holder<ChunkStore>[] holders)`
- **method** `new UnsupportedOperationException("Serialise is not allowed for BlockStateChunk")`

