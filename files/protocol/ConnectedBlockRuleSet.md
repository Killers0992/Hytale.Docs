# protocol/ConnectedBlockRuleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ConnectedBlockRuleSet.java`

## Types

### class `ConnectedBlockRuleSet`

```java
public class ConnectedBlockRuleSet
```

#### Fields

- `ConnectedBlockRuleSet copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ConnectedBlockRuleSet obj`
- `return obj`
- `ConnectedBlockRuleSet other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `RoofConnectedBlockRuleSet roof`  
  _public_
- `int roofOffset`
- `int roofOffsetSlot`
- `ValidationResult roofResult`
- `int size`
- `return size`
- `StairConnectedBlockRuleSet stair`  
  _public_
- `int stairOffset`
- `int stairOffsetSlot`
- `ValidationResult stairResult`
- `int startPos`
- `return true`
- `ConnectedBlockRuleSetType type`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `ConnectedBlockRuleSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `public ConnectedBlockRuleSet(@Nonnull ConnectedBlockRuleSetType type, @Nullable StairConnectedBlockRuleSet stair, @Nullable RoofConnectedBlockRuleSet roof)`
- **method** `public ConnectedBlockRuleSet(@Nonnull ConnectedBlockRuleSet other)`
- **method** `new ConnectedBlockRuleSet()`
- **method** `new ConnectedBlockRuleSet()`
- **method** `public ConnectedBlockRuleSet()`
- **method** `ConnectedBlockRuleSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid offset for Stair")`
- **ctor** `error("Offset out of bounds for Stair")`
- **ctor** `error("Invalid offset for Roof")`
- **ctor** `error("Offset out of bounds for Roof")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `hash(new Object[] { this.type, this.stair, this.roof })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.stair != null)`
- **ctor** `if(this.roof != null)`
- **ctor** `if(stairOffset < 0)`
- **ctor** `if(roofOffset < 0)`
- **ctor** `if(obj instanceof ConnectedBlockRuleSet)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(stairOffsetSlot, -1)`
- **ctor** `setIntLE(roofOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

