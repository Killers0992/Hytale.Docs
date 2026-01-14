# protocol/Animation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Animation.java`

## Types

### class `Animation`

```java
public class Animation
```

#### Fields

- `int arrLen`
- `float blendingDuration`  
  _public_
- `Animation copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int[] footstepIntervals`  
  _public_
- `int footstepIntervalsCount`
- `< footstepIntervalsCount`
- `int footstepIntervalsCount`
- `int footstepIntervalsOffset`
- `int footstepIntervalsOffsetSlot`
- `int i`
- `boolean looping`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameOffset`
- `int nameOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `Animation obj`
- `return obj`
- `Animation other`
- `int passiveLoopCount`  
  _public_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int soundEventIndex`  
  _public_
- `float speed`  
  _public_
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `float weight`  
  _public_

#### Methods / Constructors

- **method** `public Animation(@Nullable String name, float speed, float blendingDuration, boolean looping, float weight, @Nullable int[] footstepIntervals, int soundEventIndex, int passiveLoopCount)`
- **method** `public Animation(@Nonnull Animation other)`
- **method** `new Animation()`
- **method** `new Animation()`
- **method** `public Animation()`
- **ctor** `arrayTooLong("FootstepIntervals", footstepIntervalsCount, 4096000)`
- **ctor** `arrayTooLong("FootstepIntervals", this.footstepIntervals.length, 4096000)`
- **method** `Animation clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `Animation deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for FootstepIntervals")`
- **ctor** `error("Offset out of bounds for FootstepIntervals")`
- **ctor** `error("Invalid array count for FootstepIntervals")`
- **ctor** `error("FootstepIntervals exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading FootstepIntervals")`
- **ctor** `for(int i = 0; i < footstepIntervalsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(varPos1 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.name)`
- **ctor** `hashCode(this.speed)`
- **ctor** `hashCode(this.blendingDuration)`
- **ctor** `hashCode(this.looping)`
- **ctor** `hashCode(this.weight)`
- **ctor** `hashCode(this.footstepIntervals)`
- **ctor** `hashCode(this.soundEventIndex)`
- **ctor** `hashCode(this.passiveLoopCount)`
- **ctor** `if(this.name != null)`
- **ctor** `if(this.footstepIntervals != null)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(footstepIntervalsOffset < 0)`
- **ctor** `if(footstepIntervalsCount < 0)`
- **ctor** `if(footstepIntervalsCount > 4096000)`
- **ctor** `if(obj instanceof Animation)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("FootstepIntervals", footstepIntervalsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(footstepIntervalsOffsetSlot, -1)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.footstepIntervals.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.looping ? 1 : 0)`
- **ctor** `writeFloatLE(this.speed)`
- **ctor** `writeFloatLE(this.blendingDuration)`
- **ctor** `writeFloatLE(this.weight)`
- **ctor** `writeIntLE(this.soundEventIndex)`
- **ctor** `writeIntLE(this.passiveLoopCount)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.name, 4096000)`

