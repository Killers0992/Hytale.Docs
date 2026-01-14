# protocol/BlockSelectorToolData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockSelectorToolData.java`

## Types

### class `BlockSelectorToolData`

```java
public class BlockSelectorToolData
```

#### Fields

- `BlockSelectorToolData copy`
- `return copy`
- `float durabilityLossOnUse`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BlockSelectorToolData obj`
- `return obj`
- `BlockSelectorToolData other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BlockSelectorToolData()`
- **method** `public BlockSelectorToolData(float durabilityLossOnUse)`
- **method** `public BlockSelectorToolData(@Nonnull BlockSelectorToolData other)`
- **method** `new BlockSelectorToolData()`
- **method** `new BlockSelectorToolData()`
- **method** `BlockSelectorToolData clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockSelectorToolData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BlockSelectorToolData)`
- **ctor** `return(this.durabilityLossOnUse == other.durabilityLossOnUse)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.durabilityLossOnUse)`

