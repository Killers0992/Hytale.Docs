# protocol/ItemReticleConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemReticleConfig.java`

## Types

### class `ItemReticleConfig`

```java
public class ItemReticleConfig
```

#### Fields

- `int arrLen`
- `< arrLen`
- `String[] base`  
  _public_
- `int baseCount`
- `< baseCount`
- `int baseCount`
- `< baseCount`
- `int baseOffset`
- `int baseOffsetSlot`
- `int baseSize`
- `ItemReticle> clientEvents`
- `int clientEventsCount`
- `< clientEventsCount`
- `int clientEventsCount`
- `< clientEventsCount`
- `int clientEventsOffset`
- `int clientEventsOffsetSlot`
- `int clientEventsSize`
- `ItemReticleConfig copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int dictPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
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
- `int key`
- `ItemReticleClientEvent key`
- `ItemReticle> m`
- `ItemReticle> m`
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
- `ItemReticleConfig obj`
- `return obj`
- `ItemReticleConfig other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int result`
- `return result`
- `ItemReticle> serverEvents`
- `int serverEventsCount`
- `< serverEventsCount`
- `int serverEventsCount`
- `< serverEventsCount`
- `int serverEventsOffset`
- `int serverEventsOffsetSlot`
- `int serverEventsSize`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `ItemReticle val`
- `ItemReticle val`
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

#### Methods / Constructors

- **ctor** `arrayTooLong("Base", baseCount, 4096000)`
- **ctor** `arrayTooLong("Base", this.base.length, 4096000)`
- **method** `ItemReticleConfig clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, dictPos)`
- **ctor** `computeBytesConsumed(buf, dictPos)`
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
- **method** `ItemReticleConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `deserialize(buf, dictPos)`
- **ctor** `dictionaryTooLarge("ServerEvents", serverEventsCount, 4096000)`
- **ctor** `dictionaryTooLarge("ClientEvents", clientEventsCount, 4096000)`
- **ctor** `duplicateKey("clientEvents", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `error("Invalid offset for Id")`
- **ctor** `error("Offset out of bounds for Id")`
- **ctor** `error("Invalid string length for Id")`
- **ctor** `error("Id exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Id")`
- **ctor** `error("Invalid offset for Base")`
- **ctor** `error("Offset out of bounds for Base")`
- **ctor** `error("Invalid array count for Base")`
- **ctor** `error("Base exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Base")`
- **ctor** `error("Buffer overflow reading string in Base")`
- **ctor** `error("Invalid offset for ServerEvents")`
- **ctor** `error("Offset out of bounds for ServerEvents")`
- **ctor** `error("Invalid dictionary count for ServerEvents")`
- **ctor** `error("ServerEvents exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid offset for ClientEvents")`
- **ctor** `error("Offset out of bounds for ClientEvents")`
- **ctor** `error("Invalid dictionary count for ClientEvents")`
- **ctor** `error("ClientEvents exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < baseCount; i++)`
- **ctor** `for(int i = 0; i < serverEventsCount; i++)`
- **ctor** `for(int i = 0; i < clientEventsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < baseCount; i++)`
- **ctor** `for(int i = 0; i < serverEventsCount; i++)`
- **ctor** `for(int i = 0; i < clientEventsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.id)`
- **ctor** `hashCode(this.serverEvents)`
- **ctor** `hashCode(this.clientEvents)`
- **ctor** `if(this.id != null)`
- **ctor** `if(this.base != null)`
- **ctor** `if(this.base != null)`
- **ctor** `if(this.serverEvents != null)`
- **ctor** `if(this.clientEvents != null)`
- **ctor** `if(idOffset < 0)`
- **ctor** `if(idLen < 0)`
- **ctor** `if(idLen > 4096000)`
- **ctor** `if(baseOffset < 0)`
- **ctor** `if(baseCount < 0)`
- **ctor** `if(baseCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(serverEventsOffset < 0)`
- **ctor** `if(serverEventsCount < 0)`
- **ctor** `if(serverEventsCount > 4096000)`
- **ctor** `if(clientEventsOffset < 0)`
- **ctor** `if(clientEventsCount < 0)`
- **ctor** `if(clientEventsCount > 4096000)`
- **ctor** `if(this.serverEvents != null)`
- **ctor** `if(this.clientEvents != null)`
- **ctor** `if(obj instanceof ItemReticleConfig)`
- **method** `public ItemReticleConfig(@Nullable String id, @Nullable String[] base, @Nullable Map<Integer, ItemReticle> serverEvents, @Nullable Map<ItemReticleClientEvent, ItemReticle> clientEvents)`
- **method** `public ItemReticleConfig()`
- **method** `public ItemReticleConfig(@Nonnull ItemReticleConfig other)`
- **method** `new ItemReticleConfig()`
- **method** `new ItemReticleConfig()`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Id", idLen)`
- **ctor** `negativeLength("Base", baseCount)`
- **ctor** `negativeLength("base[" + i + "]", strLen)`
- **ctor** `negativeLength("ServerEvents", serverEventsCount)`
- **ctor** `negativeLength("ClientEvents", clientEventsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(idOffsetSlot, -1)`
- **ctor** `setIntLE(baseOffsetSlot, -1)`
- **ctor** `setIntLE(serverEventsOffsetSlot, -1)`
- **ctor** `setIntLE(clientEventsOffsetSlot, -1)`
- **ctor** `stringSize(this.id)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("Id", idLen, 4096000)`
- **ctor** `stringTooLong("base[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.base.length)`
- **ctor** `writeByte(nullBits)`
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
- **ctor** `writeVarString(buf, this.id, 4096000)`
- **ctor** `writeVarString(buf, item, 4096000)`

