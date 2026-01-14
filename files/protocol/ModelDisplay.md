# protocol/ModelDisplay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelDisplay.java`

## Types

### class `ModelDisplay`

```java
public class ModelDisplay
```

#### Fields

- `String attachTo`  
  _public_
- `int attachToLen`
- `int attachToLen`
- `int attachToOffset`
- `int attachToOffsetSlot`
- `ModelDisplay copy`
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
- `String node`  
  _public_
- `int nodeLen`
- `int nodeLen`
- `int nodeOffset`
- `int nodeOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `ModelDisplay obj`
- `return obj`
- `ModelDisplay other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector3f rotation`  
  _public_
- `Vector3f scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `Vector3f translation`  
  _public_
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `ModelDisplay clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelDisplay deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **ctor** `deserialize(buf, offset + 25)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 45 bytes")`
- **ctor** `error("Invalid offset for Node")`
- **ctor** `error("Offset out of bounds for Node")`
- **ctor** `error("Invalid string length for Node")`
- **ctor** `error("Node exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Node")`
- **ctor** `error("Invalid offset for AttachTo")`
- **ctor** `error("Offset out of bounds for AttachTo")`
- **ctor** `error("Invalid string length for AttachTo")`
- **ctor** `error("AttachTo exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading AttachTo")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `hash(new Object[] { this.node, this.attachTo, this.translation, this.rotation, this.scale })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.translation != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(this.scale != null)`
- **ctor** `if(this.node != null)`
- **ctor** `if(this.attachTo != null)`
- **ctor** `if(nodeOffset < 0)`
- **ctor** `if(nodeLen < 0)`
- **ctor** `if(nodeLen > 4096000)`
- **ctor** `if(attachToOffset < 0)`
- **ctor** `if(attachToLen < 0)`
- **ctor** `if(attachToLen > 4096000)`
- **ctor** `if(obj instanceof ModelDisplay)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelDisplay(@Nullable String node, @Nullable String attachTo, @Nullable Vector3f translation, @Nullable Vector3f rotation, @Nullable Vector3f scale)`
- **method** `public ModelDisplay()`
- **method** `public ModelDisplay(@Nonnull ModelDisplay other)`
- **method** `new ModelDisplay()`
- **method** `new ModelDisplay()`
- **ctor** `negativeLength("Node", nodeLen)`
- **ctor** `negativeLength("AttachTo", attachToLen)`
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
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(nodeOffsetSlot, -1)`
- **ctor** `setIntLE(attachToOffsetSlot, -1)`
- **ctor** `stringSize(this.node)`
- **ctor** `stringSize(this.attachTo)`
- **ctor** `stringTooLong("Node", nodeLen, 4096000)`
- **ctor** `stringTooLong("AttachTo", attachToLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.node, 4096000)`
- **ctor** `writeVarString(buf, this.attachTo, 4096000)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

