# protocol/ItemUtility.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemUtility.java`

## Types

### class `ItemUtility`

```java
public class ItemUtility
```

#### Fields

- `int al`
- `< al`
- `int arrLen`
- `boolean compatible`  
  _public_
- `ItemUtility copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int[] entityStatsToClear`  
  _public_
- `int entityStatsToClearCount`
- `< entityStatsToClearCount`
- `int entityStatsToClearCount`
- `int entityStatsToClearOffset`
- `int entityStatsToClearOffsetSlot`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int j`
- `int key`
- `Modifier[]> m`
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
- `ItemUtility obj`
- `return obj`
- `ItemUtility other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int startPos`
- `Modifier[]> statModifiers`
- `int statModifiersCount`
- `< statModifiersCount`
- `int statModifiersCount`
- `< statModifiersCount`
- `int statModifiersOffset`
- `int statModifiersOffsetSlot`
- `int statModifiersSize`
- `return true`
- `boolean usable`  
  _public_
- `Modifier[] val`
- `int valIdx`
- `int valLen`
- `< valLen`
- `int valueArrCount`
- `< valueArrCount`
- `int valueArrIdx`
- `int valVarLen`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("EntityStatsToClear", entityStatsToClearCount, 4096000)`
- **ctor** `arrayTooLong("val", valLen, 64)`
- **ctor** `arrayTooLong("EntityStatsToClear", this.entityStatsToClear.length, 4096000)`
- **method** `ItemUtility clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `ItemUtility deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("StatModifiers", statModifiersCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 11 bytes")`
- **ctor** `error("Invalid offset for EntityStatsToClear")`
- **ctor** `error("Offset out of bounds for EntityStatsToClear")`
- **ctor** `error("Invalid array count for EntityStatsToClear")`
- **ctor** `error("EntityStatsToClear exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading EntityStatsToClear")`
- **ctor** `error("Invalid offset for StatModifiers")`
- **ctor** `error("Offset out of bounds for StatModifiers")`
- **ctor** `error("Invalid dictionary count for StatModifiers")`
- **ctor** `error("StatModifiers exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid array count for value")`
- **ctor** `for(int i = 0; i < entityStatsToClearCount; i++)`
- **ctor** `for(int i = 0; i < statModifiersCount; i++)`
- **ctor** `for(int valIdx = 0; valIdx < valLen; valIdx++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < statModifiersCount; i++)`
- **ctor** `for(int valueArrIdx = 0; valueArrIdx < valueArrCount; valueArrIdx++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(varPos0 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 3)`
- **ctor** `getIntLE(offset + 7)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.usable)`
- **ctor** `hashCode(this.compatible)`
- **ctor** `hashCode(this.entityStatsToClear)`
- **ctor** `hashCode(this.statModifiers)`
- **ctor** `if(this.entityStatsToClear != null)`
- **ctor** `if(this.statModifiers != null)`
- **ctor** `if(entityStatsToClearOffset < 0)`
- **ctor** `if(entityStatsToClearCount < 0)`
- **ctor** `if(entityStatsToClearCount > 4096000)`
- **ctor** `if(statModifiersOffset < 0)`
- **ctor** `if(statModifiersCount < 0)`
- **ctor** `if(statModifiersCount > 4096000)`
- **ctor** `if(valueArrCount < 0)`
- **ctor** `if(this.statModifiers != null)`
- **ctor** `if(obj instanceof ItemUtility)`
- **method** `public ItemUtility()`
- **method** `public ItemUtility(boolean usable, boolean compatible, @Nullable int[] entityStatsToClear, @Nullable Map<Integer, Modifier[]> statModifiers)`
- **method** `public ItemUtility(@Nonnull ItemUtility other)`
- **method** `new ItemUtility()`
- **method** `new ItemUtility()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, dictPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("EntityStatsToClear", entityStatsToClearCount)`
- **ctor** `negativeLength("StatModifiers", statModifiersCount)`
- **ctor** `negativeLength("val", valLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, dictPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(entityStatsToClearOffsetSlot, -1)`
- **ctor** `setIntLE(statModifiersOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.entityStatsToClear.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.usable ? 1 : 0)`
- **ctor** `writeByte(this.compatible ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

