# protocol/packets/interface_/CustomPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/CustomPage.java`

## Types

### class `CustomPage`

```java
public class CustomPage implements Packet /* */
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `boolean clear`  
  _public_
- `CustomUICommand[] commands`  
  _public_
- `int commandsCount`
- `< commandsCount`
- `int commandsCount`
- `< commandsCount`
- `int commandsOffset`
- `int commandsOffsetSlot`
- `int commandsSize`
- `CustomPage copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `CustomUIEventBinding[] eventBindings`  
  _public_
- `int eventBindingsCount`
- `< eventBindingsCount`
- `int eventBindingsCount`
- `< eventBindingsCount`
- `int eventBindingsOffset`
- `int eventBindingsOffsetSlot`
- `int eventBindingsSize`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isInitial`  
  _public_
- `String key`  
  _public_
- `int keyLen`
- `int keyLen`
- `int keyOffset`
- `int keyOffsetSlot`
- `CustomPageLifetime lifetime`  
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
- `CustomPage obj`
- `return obj`
- `CustomPage other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **ctor** `arrayTooLong("Commands", commandsCount, 4096000)`
- **ctor** `arrayTooLong("EventBindings", eventBindingsCount, 4096000)`
- **ctor** `arrayTooLong("Commands", this.commands.length, 4096000)`
- **ctor** `arrayTooLong("EventBindings", this.eventBindings.length, 4096000)`
- **method** `CustomPage clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `public CustomPage(@Nullable String key, boolean isInitial, boolean clear, @Nonnull CustomPageLifetime lifetime, @Nullable CustomUICommand[] commands, @Nullable CustomUIEventBinding[] eventBindings)`
- **method** `public CustomPage(@Nonnull CustomPage other)`
- **method** `new CustomPage()`
- **method** `new CustomPage()`
- **method** `public CustomPage()`
- **method** `CustomPage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `error("Invalid offset for Key")`
- **ctor** `error("Offset out of bounds for Key")`
- **ctor** `error("Invalid string length for Key")`
- **ctor** `error("Key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Key")`
- **ctor** `error("Invalid offset for Commands")`
- **ctor** `error("Offset out of bounds for Commands")`
- **ctor** `error("Invalid array count for Commands")`
- **ctor** `error("Commands exceeds max length 4096000")`
- **ctor** `error("Invalid offset for EventBindings")`
- **ctor** `error("Offset out of bounds for EventBindings")`
- **ctor** `error("Invalid array count for EventBindings")`
- **ctor** `error("EventBindings exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < commandsCount; i++)`
- **ctor** `for(int i = 0; i < eventBindingsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < commandsCount; i++)`
- **ctor** `for(int i = 0; i < eventBindingsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.key)`
- **ctor** `hashCode(this.isInitial)`
- **ctor** `hashCode(this.clear)`
- **ctor** `hashCode(this.lifetime)`
- **ctor** `if(this.key != null)`
- **ctor** `if(this.commands != null)`
- **ctor** `if(this.eventBindings != null)`
- **ctor** `if(this.commands != null)`
- **ctor** `if(this.eventBindings != null)`
- **ctor** `if(keyOffset < 0)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(commandsOffset < 0)`
- **ctor** `if(commandsCount < 0)`
- **ctor** `if(commandsCount > 4096000)`
- **ctor** `if(eventBindingsOffset < 0)`
- **ctor** `if(eventBindingsCount < 0)`
- **ctor** `if(eventBindingsCount > 4096000)`
- **ctor** `if(obj instanceof CustomPage)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Key", keyLen)`
- **ctor** `negativeLength("Commands", commandsCount)`
- **ctor** `negativeLength("EventBindings", eventBindingsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(keyOffsetSlot, -1)`
- **ctor** `setIntLE(commandsOffsetSlot, -1)`
- **ctor** `setIntLE(eventBindingsOffsetSlot, -1)`
- **ctor** `stringSize(this.key)`
- **ctor** `stringTooLong("Key", keyLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.commands.length)`
- **ctor** `write(buf, this.eventBindings.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.isInitial ? 1 : 0)`
- **ctor** `writeByte(this.clear ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.key, 4096000)`

