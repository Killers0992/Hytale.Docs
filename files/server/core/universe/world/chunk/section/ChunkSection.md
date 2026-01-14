# server/core/universe/world/chunk/section/ChunkSection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/ChunkSection.java`

## Types

### class `ChunkSection`

```java
public class ChunkSection implements Component<ChunkStore> /* */
```

#### Fields

- `Ref<ChunkStore> chunkColumnReference`  
  _private_
- `BuilderCodec<ChunkSection> CODEC`  
  _final_
- `return this`
- `int x`  
  _private_
- `int y`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public ChunkSection(Ref<ChunkStore> chunkColumnReference, int x, int y, int z)`
- **method** `private ChunkSection()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `Ref<ChunkStore> getChunkColumnReference()`  
  _public_
- **ctor** `getChunkSectionComponentType()`
- **method** `ChunkSection> getComponentType()`
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **method** `void load(Ref<ChunkStore> chunkReference, int x, int y, int z)`  
  _public_

