# protocol/EntityEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityEffect.java`

## Types

### class `EntityEffect`

```java
public class EntityEffect
```

#### Fields

- `ApplicationEffects applicationEffects`  
  _public_
- `int applicationEffectsOffset`
- `int applicationEffectsOffsetSlot`
- `ValidationResult applicationEffectsResult`
- `EntityEffect copy`
- `return copy`
- `double damageCalculatorCooldown`  
  _public_
- `boolean debuff`  
  _public_
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `float duration`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `boolean infinite`  
  _public_
- `int key`
- `int localRemovalSoundEventIndex`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `ModelOverride modelOverride`  
  _public_
- `int modelOverrideOffset`
- `int modelOverrideOffsetSlot`
- `ValidationResult modelOverrideResult`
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
- `EntityEffect obj`
- `return obj`
- `EntityEffect other`
- `OverlapBehavior overlapBehavior`  
  _public_
- `int pos`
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
- `int pos5`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `Float> statModifiers`
- `int statModifiersCount`
- `< statModifiersCount`
- `int statModifiersCount`
- `< statModifiersCount`
- `int statModifiersOffset`
- `int statModifiersOffsetSlot`
- `String statusEffectIcon`  
  _public_
- `int statusEffectIconLen`
- `int statusEffectIconLen`
- `int statusEffectIconOffset`
- `int statusEffectIconOffsetSlot`
- `return true`
- `float val`
- `ValueType valueType`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`
- `int worldRemovalSoundEventIndex`  
  _public_

#### Methods / Constructors

- **method** `EntityEffect clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `EntityEffect deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos3)`
- **ctor** `dictionaryTooLarge("StatModifiers", statModifiersCount, 4096000)`
- **method** `public EntityEffect(@Nullable String id, @Nullable String name, @Nullable ApplicationEffects applicationEffects, int worldRemovalSoundEventIndex, int localRemovalSoundEventIndex, @Nullable ModelOverride modelOverride, float duration, boolean infinite, boolean debuff, @Nullable String statusEffectIcon, @Nonnull OverlapBehavior overlapBehavior, double damageCalculatorCooldown, @Nullable Map<Integer, Float> statModifiers, @Nonnull ValueType valueType)`
- **method** `public EntityEffect(@Nonnull EntityEffect other)`
- **method** `new EntityEffect()`
- **method** `new EntityEffect()`
- **method** `public EntityEffect()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 49 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for ApplicationEffects")`
- **ctor** `error("Offset out of bounds for ApplicationEffects")`
- **ctor** `error("Invalid offset for ModelOverride")`
- **ctor** `error("Offset out of bounds for ModelOverride")`
- **ctor** `error("Invalid offset for StatusEffectIcon")`
- **ctor** `error("Offset out of bounds for StatusEffectIcon")`
- **ctor** `error("Invalid string length for StatusEffectIcon")`
- **ctor** `error("StatusEffectIcon exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading StatusEffectIcon")`
- **ctor** `error("Invalid offset for StatModifiers")`
- **ctor** `error("Offset out of bounds for StatModifiers")`
- **ctor** `error("Invalid dictionary count for StatModifiers")`
- **ctor** `error("StatModifiers exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < statModifiersCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < statModifiersCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getDoubleLE(offset + 16)`
- **ctor** `getFloatLE(offset + 9)`
- **ctor** `getFloatLE(dictPos)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 25)`
- **ctor** `getIntLE(offset + 29)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.id != null)`
- **ctor** `if(this.name != null)`
- **ctor** `if(this.applicationEffects != null)`
- **ctor** `if(this.modelOverride != null)`
- **ctor** `if(this.statusEffectIcon != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(applicationEffectsOffset < 0)`
- **ctor** `if(modelOverrideOffset < 0)`
- **ctor** `if(statusEffectIconOffset < 0)`
- **ctor** `if(statusEffectIconLen < 0)`
- **ctor** `if(statusEffectIconLen > 4096000)`
- **ctor** `if(statModifiersOffset < 0)`
- **ctor** `if(statModifiersCount < 0)`
- **ctor** `if(statModifiersCount > 4096000)`
- **ctor** `if(obj instanceof EntityEffect)`
- **ctor** `length(buf, varPos5)`
- **ctor** `length(buf, pos5)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("StatusEffectIcon", statusEffectIconLen)`
- **ctor** `negativeLength("StatModifiers", statModifiersCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(applicationEffectsOffsetSlot, -1)`
- **ctor** `setIntLE(modelOverrideOffsetSlot, -1)`
- **ctor** `setIntLE(statusEffectIconOffsetSlot, -1)`
- **ctor** `setIntLE(statModifiersOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.statusEffectIcon)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("StatusEffectIcon", statusEffectIconLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.infinite ? 1 : 0)`
- **ctor** `writeByte(this.debuff ? 1 : 0)`
- **ctor** `writeDoubleLE(this.damageCalculatorCooldown)`
- **ctor** `writeFloatLE(this.duration)`
- **ctor** `writeIntLE(this.worldRemovalSoundEventIndex)`
- **ctor** `writeIntLE(this.localRemovalSoundEventIndex)`
- **ctor** `writeIntLE(0)`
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
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, this.name, 4096000)`
- **ctor** `writeVarString(buf, this.statusEffectIcon, 4096000)`

