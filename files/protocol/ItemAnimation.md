# protocol/ItemAnimation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemAnimation.java`

## Types

### class `ItemAnimation`

```java
public class ItemAnimation
```

#### Fields

- `float blendingDuration`  
  _public_
- `boolean clipsGeometry`  
  _public_
- `ItemAnimation copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `String firstPerson`  
  _public_
- `int firstPersonLen`
- `int firstPersonLen`
- `int firstPersonOffset`
- `int firstPersonOffsetSlot`
- `String firstPersonOverride`  
  _public_
- `int firstPersonOverrideLen`
- `int firstPersonOverrideLen`
- `int firstPersonOverrideOffset`
- `int firstPersonOverrideOffsetSlot`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean keepPreviousFirstPersonAnimation`  
  _public_
- `boolean looping`  
  _public_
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
- `ItemAnimation obj`
- `return obj`
- `ItemAnimation other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `float speed`  
  _public_
- `int startPos`
- `String thirdPerson`  
  _public_
- `String thirdPersonFace`  
  _public_
- `int thirdPersonFaceLen`
- `int thirdPersonFaceLen`
- `int thirdPersonFaceOffset`
- `int thirdPersonFaceOffsetSlot`
- `int thirdPersonLen`
- `int thirdPersonLen`
- `String thirdPersonMoving`  
  _public_
- `int thirdPersonMovingLen`
- `int thirdPersonMovingLen`
- `int thirdPersonMovingOffset`
- `int thirdPersonMovingOffsetSlot`
- `int thirdPersonOffset`
- `int thirdPersonOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`

#### Methods / Constructors

- **method** `ItemAnimation clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemAnimation deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 32 bytes")`
- **ctor** `error("Invalid offset for ThirdPerson")`
- **ctor** `error("Offset out of bounds for ThirdPerson")`
- **ctor** `error("Invalid string length for ThirdPerson")`
- **ctor** `error("ThirdPerson exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ThirdPerson")`
- **ctor** `error("Invalid offset for ThirdPersonMoving")`
- **ctor** `error("Offset out of bounds for ThirdPersonMoving")`
- **ctor** `error("Invalid string length for ThirdPersonMoving")`
- **ctor** `error("ThirdPersonMoving exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ThirdPersonMoving")`
- **ctor** `error("Invalid offset for ThirdPersonFace")`
- **ctor** `error("Offset out of bounds for ThirdPersonFace")`
- **ctor** `error("Invalid string length for ThirdPersonFace")`
- **ctor** `error("ThirdPersonFace exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ThirdPersonFace")`
- **ctor** `error("Invalid offset for FirstPerson")`
- **ctor** `error("Offset out of bounds for FirstPerson")`
- **ctor** `error("Invalid string length for FirstPerson")`
- **ctor** `error("FirstPerson exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FirstPerson")`
- **ctor** `error("Invalid offset for FirstPersonOverride")`
- **ctor** `error("Offset out of bounds for FirstPersonOverride")`
- **ctor** `error("Invalid string length for FirstPersonOverride")`
- **ctor** `error("FirstPersonOverride exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FirstPersonOverride")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **ctor** `getIntLE(offset + 28)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **ctor** `getIntLE(offset + 28)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 20)`
- **ctor** `getIntLE(offset + 24)`
- **ctor** `getIntLE(offset + 28)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.thirdPerson != null)`
- **ctor** `if(this.thirdPersonMoving != null)`
- **ctor** `if(this.thirdPersonFace != null)`
- **ctor** `if(this.firstPerson != null)`
- **ctor** `if(this.firstPersonOverride != null)`
- **ctor** `if(thirdPersonOffset < 0)`
- **ctor** `if(thirdPersonLen < 0)`
- **ctor** `if(thirdPersonLen > 4096000)`
- **ctor** `if(thirdPersonMovingOffset < 0)`
- **ctor** `if(thirdPersonMovingLen < 0)`
- **ctor** `if(thirdPersonMovingLen > 4096000)`
- **ctor** `if(thirdPersonFaceOffset < 0)`
- **ctor** `if(thirdPersonFaceLen < 0)`
- **ctor** `if(thirdPersonFaceLen > 4096000)`
- **ctor** `if(firstPersonOffset < 0)`
- **ctor** `if(firstPersonLen < 0)`
- **ctor** `if(firstPersonLen > 4096000)`
- **ctor** `if(firstPersonOverrideOffset < 0)`
- **ctor** `if(firstPersonOverrideLen < 0)`
- **ctor** `if(firstPersonOverrideLen > 4096000)`
- **ctor** `if(obj instanceof ItemAnimation)`
- **method** `public ItemAnimation(@Nullable String thirdPerson, @Nullable String thirdPersonMoving, @Nullable String thirdPersonFace, @Nullable String firstPerson, @Nullable String firstPersonOverride, boolean keepPreviousFirstPersonAnimation, float speed, float blendingDuration, boolean looping, boolean clipsGeometry)`
- **method** `public ItemAnimation(@Nonnull ItemAnimation other)`
- **method** `new ItemAnimation()`
- **method** `new ItemAnimation()`
- **method** `public ItemAnimation()`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ThirdPerson", thirdPersonLen)`
- **ctor** `negativeLength("ThirdPersonMoving", thirdPersonMovingLen)`
- **ctor** `negativeLength("ThirdPersonFace", thirdPersonFaceLen)`
- **ctor** `negativeLength("FirstPerson", firstPersonLen)`
- **ctor** `negativeLength("FirstPersonOverride", firstPersonOverrideLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(thirdPersonOffsetSlot, -1)`
- **ctor** `setIntLE(thirdPersonMovingOffsetSlot, -1)`
- **ctor** `setIntLE(thirdPersonFaceOffsetSlot, -1)`
- **ctor** `setIntLE(firstPersonOffsetSlot, -1)`
- **ctor** `setIntLE(firstPersonOverrideOffsetSlot, -1)`
- **ctor** `stringSize(this.thirdPerson)`
- **ctor** `stringSize(this.thirdPersonMoving)`
- **ctor** `stringSize(this.thirdPersonFace)`
- **ctor** `stringSize(this.firstPerson)`
- **ctor** `stringSize(this.firstPersonOverride)`
- **ctor** `stringTooLong("ThirdPerson", thirdPersonLen, 4096000)`
- **ctor** `stringTooLong("ThirdPersonMoving", thirdPersonMovingLen, 4096000)`
- **ctor** `stringTooLong("ThirdPersonFace", thirdPersonFaceLen, 4096000)`
- **ctor** `stringTooLong("FirstPerson", firstPersonLen, 4096000)`
- **ctor** `stringTooLong("FirstPersonOverride", firstPersonOverrideLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.keepPreviousFirstPersonAnimation ? 1 : 0)`
- **ctor** `writeByte(this.looping ? 1 : 0)`
- **ctor** `writeByte(this.clipsGeometry ? 1 : 0)`
- **ctor** `writeFloatLE(this.speed)`
- **ctor** `writeFloatLE(this.blendingDuration)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.thirdPerson, 4096000)`
- **ctor** `writeVarString(buf, this.thirdPersonMoving, 4096000)`
- **ctor** `writeVarString(buf, this.thirdPersonFace, 4096000)`
- **ctor** `writeVarString(buf, this.firstPerson, 4096000)`
- **ctor** `writeVarString(buf, this.firstPersonOverride, 4096000)`

