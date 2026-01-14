# protocol/packets/worldmap/ContextMenuItem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/worldmap/ContextMenuItem.java`

## Types

### class `ContextMenuItem`

```java
public class ContextMenuItem
```

#### Fields

- `String command`  
  _public_
- `int commandLen`
- `int commandLen`
- `int commandOffset`
- `int commandOffsetSlot`
- `ContextMenuItem copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `ContextMenuItem obj`
- `return obj`
- `ContextMenuItem other`
- `int pos`
- `int pos0`
- `int pos1`
- `int size`
- `return size`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `ContextMenuItem clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `public ContextMenuItem(@Nonnull String name, @Nonnull String command)`
- **method** `public ContextMenuItem(@Nonnull ContextMenuItem other)`
- **method** `new ContextMenuItem()`
- **method** `new ContextMenuItem()`
- **method** `public ContextMenuItem()`
- **method** `ContextMenuItem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 8 bytes")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for Command")`
- **ctor** `error("Offset out of bounds for Command")`
- **ctor** `error("Invalid string length for Command")`
- **ctor** `error("Command exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Command")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `hash(new Object[] { this.name, this.command })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(commandOffset < 0)`
- **ctor** `if(commandLen < 0)`
- **ctor** `if(commandLen > 4096000)`
- **ctor** `if(obj instanceof ContextMenuItem)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("Command", commandLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.command)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("Command", commandLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.name, 4096000)`
- **ctor** `writeVarString(buf, this.command, 4096000)`

