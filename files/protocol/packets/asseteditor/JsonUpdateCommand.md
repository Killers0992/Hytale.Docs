# protocol/packets/asseteditor/JsonUpdateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/JsonUpdateCommand.java`

## Types

### class `JsonUpdateCommand`

```java
public class JsonUpdateCommand
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `JsonUpdateCommand copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `String[] firstCreatedProperty`  
  _public_
- `int firstCreatedPropertyCount`
- `< firstCreatedPropertyCount`
- `int firstCreatedPropertyCount`
- `< firstCreatedPropertyCount`
- `int firstCreatedPropertyOffset`
- `int firstCreatedPropertyOffsetSlot`
- `int firstCreatedPropertySize`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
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
- `JsonUpdateCommand obj`
- `return obj`
- `JsonUpdateCommand other`
- `String[] path`  
  _public_
- `int pathCount`
- `< pathCount`
- `int pathCount`
- `< pathCount`
- `int pathOffset`
- `int pathOffsetSlot`
- `int pathSize`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `String previousValue`  
  _public_
- `int previousValueLen`
- `int previousValueLen`
- `int previousValueOffset`
- `int previousValueOffsetSlot`
- `AssetEditorRebuildCaches rebuildCaches`  
  _public_
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `int strVarLen`
- `return true`
- `JsonUpdateType type`  
  _public_
- `String value`  
  _public_
- `int valueLen`
- `int valueLen`
- `int valueOffset`
- `int valueOffsetSlot`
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
- `int varPos3`

#### Methods / Constructors

- **ctor** `arrayTooLong("Path", pathCount, 4096000)`
- **ctor** `arrayTooLong("FirstCreatedProperty", firstCreatedPropertyCount, 4096000)`
- **ctor** `arrayTooLong("Path", this.path.length, 4096000)`
- **ctor** `arrayTooLong("FirstCreatedProperty", this.firstCreatedProperty.length, 4096000)`
- **method** `JsonUpdateCommand clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `JsonUpdateCommand deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 23 bytes")`
- **ctor** `error("Invalid offset for Path")`
- **ctor** `error("Offset out of bounds for Path")`
- **ctor** `error("Invalid array count for Path")`
- **ctor** `error("Path exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Path")`
- **ctor** `error("Buffer overflow reading string in Path")`
- **ctor** `error("Invalid offset for Value")`
- **ctor** `error("Offset out of bounds for Value")`
- **ctor** `error("Invalid string length for Value")`
- **ctor** `error("Value exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Value")`
- **ctor** `error("Invalid offset for PreviousValue")`
- **ctor** `error("Offset out of bounds for PreviousValue")`
- **ctor** `error("Invalid string length for PreviousValue")`
- **ctor** `error("PreviousValue exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading PreviousValue")`
- **ctor** `error("Invalid offset for FirstCreatedProperty")`
- **ctor** `error("Offset out of bounds for FirstCreatedProperty")`
- **ctor** `error("Invalid array count for FirstCreatedProperty")`
- **ctor** `error("FirstCreatedProperty exceeds max length 4096000")`
- **ctor** `error("Invalid string length in FirstCreatedProperty")`
- **ctor** `error("Buffer overflow reading string in FirstCreatedProperty")`
- **ctor** `for(int i = 0; i < pathCount; i++)`
- **ctor** `for(int i = 0; i < firstCreatedPropertyCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < pathCount; i++)`
- **ctor** `for(int i = 0; i < firstCreatedPropertyCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.type)`
- **ctor** `hashCode(this.value)`
- **ctor** `hashCode(this.previousValue)`
- **ctor** `hashCode(this.rebuildCaches)`
- **ctor** `if(this.rebuildCaches != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.value != null)`
- **ctor** `if(this.previousValue != null)`
- **ctor** `if(this.firstCreatedProperty != null)`
- **ctor** `if(this.path != null)`
- **ctor** `if(this.firstCreatedProperty != null)`
- **ctor** `if(pathOffset < 0)`
- **ctor** `if(pathCount < 0)`
- **ctor** `if(pathCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(valueOffset < 0)`
- **ctor** `if(valueLen < 0)`
- **ctor** `if(valueLen > 4096000)`
- **ctor** `if(previousValueOffset < 0)`
- **ctor** `if(previousValueLen < 0)`
- **ctor** `if(previousValueLen > 4096000)`
- **ctor** `if(firstCreatedPropertyOffset < 0)`
- **ctor** `if(firstCreatedPropertyCount < 0)`
- **ctor** `if(firstCreatedPropertyCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof JsonUpdateCommand)`
- **method** `public JsonUpdateCommand(@Nonnull JsonUpdateType type, @Nullable String[] path, @Nullable String value, @Nullable String previousValue, @Nullable String[] firstCreatedProperty, @Nullable AssetEditorRebuildCaches rebuildCaches)`
- **method** `public JsonUpdateCommand(@Nonnull JsonUpdateCommand other)`
- **method** `new JsonUpdateCommand()`
- **method** `new JsonUpdateCommand()`
- **method** `public JsonUpdateCommand()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, varPos3)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos3)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Path", pathCount)`
- **ctor** `negativeLength("path[" + i + "]", strLen)`
- **ctor** `negativeLength("Value", valueLen)`
- **ctor** `negativeLength("PreviousValue", previousValueLen)`
- **ctor** `negativeLength("FirstCreatedProperty", firstCreatedPropertyCount)`
- **ctor** `negativeLength("firstCreatedProperty[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, elemPos)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(pathOffsetSlot, -1)`
- **ctor** `setIntLE(valueOffsetSlot, -1)`
- **ctor** `setIntLE(previousValueOffsetSlot, -1)`
- **ctor** `setIntLE(firstCreatedPropertyOffsetSlot, -1)`
- **ctor** `stringSize(elem)`
- **ctor** `stringSize(this.value)`
- **ctor** `stringSize(this.previousValue)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("path[" + i + "]", strLen, 4096000)`
- **ctor** `stringTooLong("Value", valueLen, 4096000)`
- **ctor** `stringTooLong("PreviousValue", previousValueLen, 4096000)`
- **ctor** `stringTooLong("firstCreatedProperty[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.path.length)`
- **ctor** `write(buf, this.firstCreatedProperty.length)`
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
- **ctor** `writeVarString(buf, item, 4096000)`
- **ctor** `writeVarString(buf, this.value, 4096000)`
- **ctor** `writeVarString(buf, this.previousValue, 4096000)`
- **ctor** `writeVarString(buf, item, 4096000)`
- **ctor** `writeZero(5)`

