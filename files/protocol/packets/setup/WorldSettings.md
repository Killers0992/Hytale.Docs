# protocol/packets/setup/WorldSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/WorldSettings.java`

## Types

### class `WorldSettings`

```java
public class WorldSettings implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `WorldSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `WorldSettings obj`
- `return obj`
- `WorldSettings other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `Asset[] requiredAssets`  
  _public_
- `int requiredAssetsCount`
- `< requiredAssetsCount`
- `int requiredAssetsCount`
- `< requiredAssetsCount`
- `int requiredAssetsSize`
- `int requiredAssetsVarLen`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int worldHeight`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("RequiredAssets", requiredAssetsCount, 4096000)`
- **ctor** `arrayTooLong("RequiredAssets", this.requiredAssets.length, 4096000)`
- **method** `WorldSettings clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `WorldSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for RequiredAssets")`
- **ctor** `error("RequiredAssets exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < requiredAssetsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < requiredAssetsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.worldHeight)`
- **ctor** `if(this.requiredAssets != null)`
- **ctor** `if(this.requiredAssets != null)`
- **ctor** `if(requiredAssetsCount < 0)`
- **ctor** `if(requiredAssetsCount > 4096000)`
- **ctor** `if(obj instanceof WorldSettings)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("RequiredAssets", requiredAssetsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(requiredAssetsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **method** `public WorldSettings()`
- **method** `public WorldSettings(int worldHeight, @Nullable Asset[] requiredAssets)`
- **method** `public WorldSettings(@Nonnull WorldSettings other)`
- **method** `new WorldSettings()`
- **method** `new WorldSettings()`
- **ctor** `write(buf, this.requiredAssets.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.worldHeight)`

