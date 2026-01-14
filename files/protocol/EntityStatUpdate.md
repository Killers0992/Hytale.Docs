# protocol/EntityStatUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityStatUpdate.java`

## Types

### class `EntityStatUpdate`

```java
public class EntityStatUpdate
```

#### Fields

- `EntityStatUpdate copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `Modifier> m`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `Modifier modifier`  
  _public_
- `String modifierKey`  
  _public_
- `int modifierKeyLen`
- `int modifierKeyLen`
- `int modifierKeyOffset`
- `int modifierKeyOffsetSlot`
- `Modifier> modifiers`
- `int modifiersCount`
- `< modifiersCount`
- `int modifiersCount`
- `< modifiersCount`
- `int modifiersOffset`
- `int modifiersOffsetSlot`
- `int modifiersSize`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `EntityStatUpdate obj`
- `return obj`
- `EntityStatOp op`  
  _public_
- `EntityStatUpdate other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `boolean predictable`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `Modifier val`
- `float value`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `EntityStatUpdate clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **method** `int computeSize()`  
  _public_
- **method** `EntityStatUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 7)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("Modifiers", modifiersCount, 4096000)`
- **ctor** `duplicateKey("modifiers", key)`
- **method** `public EntityStatUpdate(@Nonnull EntityStatOp op, boolean predictable, float value, @Nullable Map<String, Modifier> modifiers, @Nullable String modifierKey, @Nullable Modifier modifier)`
- **method** `public EntityStatUpdate(@Nonnull EntityStatUpdate other)`
- **method** `new EntityStatUpdate()`
- **method** `new EntityStatUpdate()`
- **method** `public EntityStatUpdate()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `error("Invalid offset for Modifiers")`
- **ctor** `error("Offset out of bounds for Modifiers")`
- **ctor** `error("Invalid dictionary count for Modifiers")`
- **ctor** `error("Modifiers exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for ModifierKey")`
- **ctor** `error("Offset out of bounds for ModifierKey")`
- **ctor** `error("Invalid string length for ModifierKey")`
- **ctor** `error("ModifierKey exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ModifierKey")`
- **ctor** `for(int i = 0; i < modifiersCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < modifiersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 3)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.modifier != null)`
- **ctor** `if(this.modifierKey != null)`
- **ctor** `if(this.modifiers != null)`
- **ctor** `if(modifiersOffset < 0)`
- **ctor** `if(modifiersCount < 0)`
- **ctor** `if(modifiersCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(modifierKeyOffset < 0)`
- **ctor** `if(modifierKeyLen < 0)`
- **ctor** `if(modifierKeyLen > 4096000)`
- **ctor** `if(this.modifiers != null)`
- **ctor** `if(obj instanceof EntityStatUpdate)`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Modifiers", modifiersCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("ModifierKey", modifierKeyLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, dictPos)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(modifiersOffsetSlot, -1)`
- **ctor** `setIntLE(modifierKeyOffsetSlot, -1)`
- **ctor** `stringSize(this.modifierKey)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("ModifierKey", modifierKeyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.predictable ? 1 : 0)`
- **ctor** `writeFloatLE(this.value)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.modifierKey, 4096000)`
- **ctor** `writeZero(6)`

