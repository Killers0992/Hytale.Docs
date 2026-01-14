# protocol/ForkedChainId.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ForkedChainId.java`

## Types

### class `ForkedChainId`

```java
public class ForkedChainId
```

#### Fields

- `ForkedChainId copy`
- `return copy`
- `int entryIndex`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `ForkedChainId forkedId`  
  _public_
- `ValidationResult forkedIdResult`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ForkedChainId obj`
- `return obj`
- `ForkedChainId other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int subIndex`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ForkedChainId clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ForkedChainId deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **method** `public ForkedChainId()`
- **method** `public ForkedChainId(int entryIndex, int subIndex, @Nullable ForkedChainId forkedId)`
- **method** `public ForkedChainId(@Nonnull ForkedChainId other)`
- **method** `new ForkedChainId()`
- **method** `new ForkedChainId()`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ForkedChainId)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entryIndex)`
- **ctor** `writeIntLE(this.subIndex)`

