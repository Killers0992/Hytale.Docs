# protocol/Equipment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Equipment.java`

## Types

### class `Equipment`

```java
public class Equipment
```

#### Fields

- `String[] armorIds`  
  _public_
- `int armorIdsCount`
- `< armorIdsCount`
- `int armorIdsCount`
- `< armorIdsCount`
- `int armorIdsOffset`
- `int armorIdsOffsetSlot`
- `int armorIdsSize`
- `int arrLen`
- `< arrLen`
- `Equipment copy`
- `return copy`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `String leftHandItemId`  
  _public_
- `int leftHandItemIdLen`
- `int leftHandItemIdLen`
- `int leftHandItemIdOffset`
- `int leftHandItemIdOffsetSlot`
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
- `Equipment obj`
- `return obj`
- `Equipment other`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `String rightHandItemId`  
  _public_
- `int rightHandItemIdLen`
- `int rightHandItemIdLen`
- `int rightHandItemIdOffset`
- `int rightHandItemIdOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **ctor** `arrayTooLong("ArmorIds", armorIdsCount, 4096000)`
- **ctor** `arrayTooLong("ArmorIds", this.armorIds.length, 4096000)`
- **method** `Equipment clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Equipment deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **method** `public Equipment()`
- **method** `public Equipment(@Nullable String[] armorIds, @Nullable String rightHandItemId, @Nullable String leftHandItemId)`
- **method** `public Equipment(@Nonnull Equipment other)`
- **method** `new Equipment()`
- **method** `new Equipment()`
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for ArmorIds")`
- **ctor** `error("Offset out of bounds for ArmorIds")`
- **ctor** `error("Invalid array count for ArmorIds")`
- **ctor** `error("ArmorIds exceeds max length 4096000")`
- **ctor** `error("Invalid string length in ArmorIds")`
- **ctor** `error("Buffer overflow reading string in ArmorIds")`
- **ctor** `error("Invalid offset for RightHandItemId")`
- **ctor** `error("Offset out of bounds for RightHandItemId")`
- **ctor** `error("Invalid string length for RightHandItemId")`
- **ctor** `error("RightHandItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading RightHandItemId")`
- **ctor** `error("Invalid offset for LeftHandItemId")`
- **ctor** `error("Offset out of bounds for LeftHandItemId")`
- **ctor** `error("Invalid string length for LeftHandItemId")`
- **ctor** `error("LeftHandItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading LeftHandItemId")`
- **ctor** `for(int i = 0; i < armorIdsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < armorIdsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.rightHandItemId)`
- **ctor** `hashCode(this.leftHandItemId)`
- **ctor** `if(this.armorIds != null)`
- **ctor** `if(this.rightHandItemId != null)`
- **ctor** `if(this.leftHandItemId != null)`
- **ctor** `if(this.armorIds != null)`
- **ctor** `if(armorIdsOffset < 0)`
- **ctor** `if(armorIdsCount < 0)`
- **ctor** `if(armorIdsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(rightHandItemIdOffset < 0)`
- **ctor** `if(rightHandItemIdLen < 0)`
- **ctor** `if(rightHandItemIdLen > 4096000)`
- **ctor** `if(leftHandItemIdOffset < 0)`
- **ctor** `if(leftHandItemIdLen < 0)`
- **ctor** `if(leftHandItemIdLen > 4096000)`
- **ctor** `if(obj instanceof Equipment)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ArmorIds", armorIdsCount)`
- **ctor** `negativeLength("armorIds[" + i + "]", strLen)`
- **ctor** `negativeLength("RightHandItemId", rightHandItemIdLen)`
- **ctor** `negativeLength("LeftHandItemId", leftHandItemIdLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, elemPos)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(armorIdsOffsetSlot, -1)`
- **ctor** `setIntLE(rightHandItemIdOffsetSlot, -1)`
- **ctor** `setIntLE(leftHandItemIdOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringSize(this.rightHandItemId)`
- **ctor** `stringSize(this.leftHandItemId)`
- **ctor** `stringTooLong("armorIds[" + i + "]", strLen, 4096000)`
- **ctor** `stringTooLong("RightHandItemId", rightHandItemIdLen, 4096000)`
- **ctor** `stringTooLong("LeftHandItemId", leftHandItemIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.armorIds.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, item, 4096000)`
- **ctor** `writeVarString(buf, this.rightHandItemId, 4096000)`
- **ctor** `writeVarString(buf, this.leftHandItemId, 4096000)`

