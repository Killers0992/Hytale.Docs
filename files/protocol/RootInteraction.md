# protocol/RootInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RootInteraction.java`

## Types

### class `RootInteraction`

```java
public class RootInteraction
```

#### Fields

- `int arrLen`
- `int arrLen`
- `float clickQueuingTimeout`  
  _public_
- `InteractionCooldown cooldown`  
  _public_
- `int cooldownOffset`
- `int cooldownOffsetSlot`
- `ValidationResult cooldownResult`
- `RootInteraction copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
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
- `int i`
- `int i`
- `String id`  
  _public_
- `int idLen`
- `int idLen`
- `int idOffset`
- `int idOffsetSlot`
- `int[] interactions`  
  _public_
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsCount`
- `int interactionsOffset`
- `int interactionsOffsetSlot`
- `GameMode key`
- `RootInteractionSettings> m`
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
- `RootInteraction obj`
- `return obj`
- `RootInteraction other`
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
- `boolean requireNewClick`  
  _public_
- `int result`
- `return result`
- `InteractionRules rules`  
  _public_
- `int rulesOffset`
- `int rulesOffsetSlot`
- `ValidationResult rulesResult`
- `RootInteractionSettings> settings`
- `int settingsCount`
- `< settingsCount`
- `int settingsCount`
- `< settingsCount`
- `int settingsOffset`
- `int settingsOffsetSlot`
- `int settingsSize`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `int[] tags`  
  _public_
- `int tagsCount`
- `< tagsCount`
- `int tagsCount`
- `int tagsOffset`
- `int tagsOffsetSlot`
- `return true`
- `RootInteractionSettings val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`

#### Methods / Constructors

- **ctor** `arrayTooLong("Interactions", interactionsCount, 4096000)`
- **ctor** `arrayTooLong("Tags", tagsCount, 4096000)`
- **ctor** `arrayTooLong("Interactions", this.interactions.length, 4096000)`
- **ctor** `arrayTooLong("Tags", this.tags.length, 4096000)`
- **method** `RootInteraction clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `RootInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `dictionaryTooLarge("Settings", settingsCount, 4096000)`
- **ctor** `duplicateKey("settings", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Interactions")`
- **ctor** `error("Offset out of bounds for Interactions")`
- **ctor** `error("Invalid array count for Interactions")`
- **ctor** `error("Interactions exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Interactions")`
- **ctor** `error("Invalid offset for Cooldown")`
- **ctor** `error("Offset out of bounds for Cooldown")`
- **ctor** `error("Invalid offset for Settings")`
- **ctor** `error("Offset out of bounds for Settings")`
- **ctor** `error("Invalid dictionary count for Settings")`
- **ctor** `error("Settings exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Rules")`
- **ctor** `error("Offset out of bounds for Rules")`
- **ctor** `error("Invalid offset for Tags")`
- **ctor** `error("Offset out of bounds for Tags")`
- **ctor** `error("Invalid array count for Tags")`
- **ctor** `error("Tags exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Tags")`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `for(int i = 0; i < tagsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < settingsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(varPos1 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(varPos5 + varIntLen + i * 4)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.interactions)`
- **ctor** `hashCode(this.cooldown)`
- **ctor** `hashCode(this.settings)`
- **ctor** `hashCode(this.rules)`
- **ctor** `hashCode(this.tags)`
- **ctor** `hashCode(this.clickQueuingTimeout)`
- **ctor** `hashCode(this.requireNewClick)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.interactions != null)`
- **ctor** `if(this.cooldown != null)`
- **ctor** `if(this.rules != null)`
- **ctor** `if(this.tags != null)`
- **ctor** `if(this.settings != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(interactionsOffset < 0)`
- **ctor** `if(interactionsCount < 0)`
- **ctor** `if(interactionsCount > 4096000)`
- **ctor** `if(cooldownOffset < 0)`
- **ctor** `if(settingsOffset < 0)`
- **ctor** `if(settingsCount < 0)`
- **ctor** `if(settingsCount > 4096000)`
- **ctor** `if(rulesOffset < 0)`
- **ctor** `if(tagsOffset < 0)`
- **ctor** `if(tagsCount < 0)`
- **ctor** `if(tagsCount > 4096000)`
- **ctor** `if(this.settings != null)`
- **ctor** `if(obj instanceof RootInteraction)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, varPos5)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Interactions", interactionsCount)`
- **ctor** `negativeLength("Settings", settingsCount)`
- **ctor** `negativeLength("Tags", tagsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `public RootInteraction(@Nullable String id, @Nullable int[] interactions, @Nullable InteractionCooldown cooldown, @Nullable Map<GameMode, RootInteractionSettings> settings, @Nullable InteractionRules rules, @Nullable int[] tags, float clickQueuingTimeout, boolean requireNewClick)`
- **method** `public RootInteraction()`
- **method** `public RootInteraction(@Nonnull RootInteraction other)`
- **method** `new RootInteraction()`
- **method** `new RootInteraction()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(interactionsOffsetSlot, -1)`
- **ctor** `setIntLE(cooldownOffsetSlot, -1)`
- **ctor** `setIntLE(settingsOffsetSlot, -1)`
- **ctor** `setIntLE(rulesOffsetSlot, -1)`
- **ctor** `setIntLE(tagsOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.interactions.length)`
- **ctor** `write(buf, this.tags.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.requireNewClick ? 1 : 0)`
- **ctor** `writeFloatLE(this.clickQueuingTimeout)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(item)`
- **ctor** `writeIntLE(item)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.id, 4096000)`

