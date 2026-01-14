# server/core/universe/world/worldgen/GeneratedChunkSection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/GeneratedChunkSection.java`

## Types

### class `GeneratedChunkSection`

```java
public class GeneratedChunkSection
```

#### Fields

- `int[] blocks`
- `int count`
- `int[] data`  
  _final_
- `return false`
- `ISectionPalette fillers`  
  _private_
- `int i`
- `int i`
- `int i`
- `int i`
- `ISectionPalette.SetResult result`
- `ISectionPalette rotations`  
  _private_
- `int[] temp`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `arraycopy(this.data, 0, this.temp, 0, 32768)`
- **ctor** `demote()`
- **ctor** `demote()`
- **method** `void deserialize(@Nonnull ByteBuf buf, int version)`  
  _public_
- **ctor** `fill(this.data, 0)`
- **ctor** `for(int i = 0; i < this.data.length; i++)`
- **ctor** `for(int i = 1; i < 32768; i++)`
- **ctor** `for(int i = 0; i < 32768; i++)`
- **ctor** `get(index)`
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **method** `int getBlock(int index)`  
  _private_
- **method** `int[] getData()`  
  _public_
- **method** `int getFiller(int x, int y, int z)`  
  _public_
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **method** `int getRotationIndex(int index)`  
  _private_
- **ctor** `if(result == ISectionPalette.SetResult.REQUIRES_PROMOTE)`
- **ctor** `if(result == ISectionPalette.SetResult.REQUIRES_PROMOTE)`
- **ctor** `if(this.temp[i] != this.temp[i - 1])`
- **method** `boolean isSolidAir()`  
  _public_
- **ctor** `promote()`
- **ctor** `promote()`
- **ctor** `readInt()`
- **method** `void reset()`  
  _public_
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `set(index, filler)`
- **ctor** `set(index, filler)`
- **ctor** `set(index, rotation)`
- **ctor** `set(index, rotation)`
- **method** `void setBlock(int x, int y, int z, int block, int rotation, int filler)`  
  _public_
- **method** `void setBlock(int index, int block, int rotation, int filler)`  
  _public_
- **method** `BlockSection toChunkSection()`  
  _public_
- **ctor** `unstableSort(this.temp)`
- **ctor** `writeInt(this.data[i])`

