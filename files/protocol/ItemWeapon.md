# protocol/ItemWeapon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemWeapon.java`

## Types

### class `ItemWeapon`

```java
public class ItemWeapon
```

#### Fields

- `int al`
- `< al`
- `int arrLen`
- `ItemWeapon copy`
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
- `ItemWeapon obj`
- `return obj`
- `ItemWeapon other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `boolean renderDualWielded`  
  _public_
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
- **method** `ItemWeapon clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `ItemWeapon deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("StatModifiers", statModifiersCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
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
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(varPos0 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.entityStatsToClear)`
- **ctor** `hashCode(this.statModifiers)`
- **ctor** `hashCode(this.renderDualWielded)`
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
- **ctor** `if(obj instanceof ItemWeapon)`
- **method** `public ItemWeapon()`
- **method** `public ItemWeapon(@Nullable int[] entityStatsToClear, @Nullable Map<Integer, Modifier[]> statModifiers, boolean renderDualWielded)`
- **method** `public ItemWeapon(@Nonnull ItemWeapon other)`
- **method** `new ItemWeapon()`
- **method** `new ItemWeapon()`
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
- **ctor** `writeByte(this.renderDualWielded ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

