# protocol/ModelParticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelParticle.java`

## Types

### class `ModelParticle`

```java
public class ModelParticle
```

#### Fields

- `Color color`  
  _public_
- `ModelParticle copy`
- `return copy`
- `boolean detachedFromModel`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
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
- `ModelParticle obj`
- `return obj`
- `ModelParticle other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector3f positionOffset`  
  _public_
- `Direction rotationOffset`  
  _public_
- `float scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `String systemId`  
  _public_
- `int systemIdLen`
- `int systemIdLen`
- `int systemIdOffset`
- `int systemIdOffsetSlot`
- `EntityPart targetEntityPart`  
  _public_
- `String targetNodeName`  
  _public_
- `int targetNodeNameLen`
- `int targetNodeNameLen`
- `int targetNodeNameOffset`
- `int targetNodeNameOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `ModelParticle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelParticle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 9)`
- **ctor** `deserialize(buf, offset + 21)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `error("Invalid offset for SystemId")`
- **ctor** `error("Offset out of bounds for SystemId")`
- **ctor** `error("Invalid string length for SystemId")`
- **ctor** `error("SystemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SystemId")`
- **ctor** `error("Invalid offset for TargetNodeName")`
- **ctor** `error("Offset out of bounds for TargetNodeName")`
- **ctor** `error("Invalid string length for TargetNodeName")`
- **ctor** `error("TargetNodeName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TargetNodeName")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **ctor** `getIntLE(offset + 34)`
- **ctor** `getIntLE(offset + 38)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.color != null)`
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(this.systemId != null)`
- **ctor** `if(this.targetNodeName != null)`
- **ctor** `if(systemIdOffset < 0)`
- **ctor** `if(systemIdLen < 0)`
- **ctor** `if(systemIdLen > 4096000)`
- **ctor** `if(targetNodeNameOffset < 0)`
- **ctor** `if(targetNodeNameLen < 0)`
- **ctor** `if(targetNodeNameLen > 4096000)`
- **ctor** `if(obj instanceof ModelParticle)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelParticle(@Nullable String systemId, float scale, @Nullable Color color, @Nonnull EntityPart targetEntityPart, @Nullable String targetNodeName, @Nullable Vector3f positionOffset, @Nullable Direction rotationOffset, boolean detachedFromModel)`
- **method** `public ModelParticle(@Nonnull ModelParticle other)`
- **method** `new ModelParticle()`
- **method** `new ModelParticle()`
- **method** `public ModelParticle()`
- **ctor** `negativeLength("SystemId", systemIdLen)`
- **ctor** `negativeLength("TargetNodeName", targetNodeNameLen)`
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
- **ctor** `setIntLE(systemIdOffsetSlot, -1)`
- **ctor** `setIntLE(targetNodeNameOffsetSlot, -1)`
- **ctor** `stringSize(this.systemId)`
- **ctor** `stringSize(this.targetNodeName)`
- **ctor** `stringTooLong("SystemId", systemIdLen, 4096000)`
- **ctor** `stringTooLong("TargetNodeName", targetNodeNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.detachedFromModel ? 1 : 0)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.systemId, 4096000)`
- **ctor** `writeVarString(buf, this.targetNodeName, 4096000)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

