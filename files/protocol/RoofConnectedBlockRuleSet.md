# protocol/RoofConnectedBlockRuleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RoofConnectedBlockRuleSet.java`

## Types

### class `RoofConnectedBlockRuleSet`

```java
public class RoofConnectedBlockRuleSet
```

#### Fields

- `RoofConnectedBlockRuleSet copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `StairConnectedBlockRuleSet hollow`  
  _public_
- `int hollowOffset`
- `int hollowOffsetSlot`
- `ValidationResult hollowResult`
- `String materialName`  
  _public_
- `int materialNameLen`
- `int materialNameLen`
- `int materialNameOffset`
- `int materialNameOffsetSlot`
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
- `RoofConnectedBlockRuleSet obj`
- `return obj`
- `RoofConnectedBlockRuleSet other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `StairConnectedBlockRuleSet regular`  
  _public_
- `int regularOffset`
- `int regularOffsetSlot`
- `ValidationResult regularResult`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `int topperBlockId`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int width`  
  _public_

#### Methods / Constructors

- **method** `RoofConnectedBlockRuleSet clone()`  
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
- **method** `RoofConnectedBlockRuleSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `error("Invalid offset for Regular")`
- **ctor** `error("Offset out of bounds for Regular")`
- **ctor** `error("Invalid offset for Hollow")`
- **ctor** `error("Offset out of bounds for Hollow")`
- **ctor** `error("Invalid offset for MaterialName")`
- **ctor** `error("Offset out of bounds for MaterialName")`
- **ctor** `error("Invalid string length for MaterialName")`
- **ctor** `error("MaterialName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading MaterialName")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.regular != null)`
- **ctor** `if(this.hollow != null)`
- **ctor** `if(this.materialName != null)`
- **ctor** `if(regularOffset < 0)`
- **ctor** `if(hollowOffset < 0)`
- **ctor** `if(materialNameOffset < 0)`
- **ctor** `if(materialNameLen < 0)`
- **ctor** `if(materialNameLen > 4096000)`
- **ctor** `if(obj instanceof RoofConnectedBlockRuleSet)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("MaterialName", materialNameLen)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `public RoofConnectedBlockRuleSet()`
- **method** `public RoofConnectedBlockRuleSet(@Nullable StairConnectedBlockRuleSet regular, @Nullable StairConnectedBlockRuleSet hollow, int topperBlockId, int width, @Nullable String materialName)`
- **method** `public RoofConnectedBlockRuleSet(@Nonnull RoofConnectedBlockRuleSet other)`
- **method** `new RoofConnectedBlockRuleSet()`
- **method** `new RoofConnectedBlockRuleSet()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(regularOffsetSlot, -1)`
- **ctor** `setIntLE(hollowOffsetSlot, -1)`
- **ctor** `setIntLE(materialNameOffsetSlot, -1)`
- **ctor** `stringSize(this.materialName)`
- **ctor** `stringTooLong("MaterialName", materialNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.topperBlockId)`
- **ctor** `writeIntLE(this.width)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.materialName, 4096000)`

