# protocol/packets/setup/RemoveAssets.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/RemoveAssets.java`

## Types

### class `RemoveAssets`

```java
public class RemoveAssets implements Packet
```

#### Fields

- `int arrLen`
- `< arrLen`
- `Asset[] asset`  
  _public_
- `int assetCount`
- `< assetCount`
- `int assetCount`
- `< assetCount`
- `int assetSize`
- `int assetVarLen`
- `RemoveAssets copy`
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
- `RemoveAssets obj`
- `return obj`
- `RemoveAssets other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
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

#### Methods / Constructors

- **ctor** `arrayTooLong("Asset", assetCount, 4096000)`
- **ctor** `arrayTooLong("Asset", this.asset.length, 4096000)`
- **method** `RemoveAssets clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `RemoveAssets deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Asset")`
- **ctor** `error("Asset exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < assetCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < assetCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.asset != null)`
- **ctor** `if(this.asset != null)`
- **ctor** `if(assetCount < 0)`
- **ctor** `if(assetCount > 4096000)`
- **ctor** `if(obj instanceof RemoveAssets)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Asset", assetCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `public RemoveAssets()`
- **method** `public RemoveAssets(@Nullable Asset[] asset)`
- **method** `public RemoveAssets(@Nonnull RemoveAssets other)`
- **method** `new RemoveAssets()`
- **method** `new RemoveAssets()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(assetCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.asset.length)`
- **ctor** `writeByte(nullBits)`

