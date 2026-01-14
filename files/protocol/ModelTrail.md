# protocol/ModelTrail.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelTrail.java`

## Types

### class `ModelTrail`

```java
public class ModelTrail
```

#### Fields

- `ModelTrail copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean fixedRotation`  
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
- `ModelTrail obj`
- `return obj`
- `ModelTrail other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `Vector3f positionOffset`  
  _public_
- `Direction rotationOffset`  
  _public_
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `EntityPart targetEntityPart`  
  _public_
- `String targetNodeName`  
  _public_
- `int targetNodeNameLen`
- `int targetNodeNameLen`
- `int targetNodeNameOffset`
- `int targetNodeNameOffsetSlot`
- `String trailId`  
  _public_
- `int trailIdLen`
- `int trailIdLen`
- `int trailIdOffset`
- `int trailIdOffsetSlot`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `ModelTrail clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelTrail deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 2)`
- **ctor** `deserialize(buf, offset + 14)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 35 bytes")`
- **ctor** `error("Invalid offset for TrailId")`
- **ctor** `error("Offset out of bounds for TrailId")`
- **ctor** `error("Invalid string length for TrailId")`
- **ctor** `error("TrailId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TrailId")`
- **ctor** `error("Invalid offset for TargetNodeName")`
- **ctor** `error("Offset out of bounds for TargetNodeName")`
- **ctor** `error("Invalid string length for TargetNodeName")`
- **ctor** `error("TargetNodeName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TargetNodeName")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **ctor** `getIntLE(offset + 27)`
- **ctor** `getIntLE(offset + 31)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.positionOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(this.trailId != null)`
- **ctor** `if(this.targetNodeName != null)`
- **ctor** `if(trailIdOffset < 0)`
- **ctor** `if(trailIdLen < 0)`
- **ctor** `if(trailIdLen > 4096000)`
- **ctor** `if(targetNodeNameOffset < 0)`
- **ctor** `if(targetNodeNameLen < 0)`
- **ctor** `if(targetNodeNameLen > 4096000)`
- **ctor** `if(obj instanceof ModelTrail)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelTrail(@Nullable String trailId, @Nonnull EntityPart targetEntityPart, @Nullable String targetNodeName, @Nullable Vector3f positionOffset, @Nullable Direction rotationOffset, boolean fixedRotation)`
- **method** `public ModelTrail(@Nonnull ModelTrail other)`
- **method** `new ModelTrail()`
- **method** `new ModelTrail()`
- **method** `public ModelTrail()`
- **ctor** `negativeLength("TrailId", trailIdLen)`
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
- **ctor** `setIntLE(trailIdOffsetSlot, -1)`
- **ctor** `setIntLE(targetNodeNameOffsetSlot, -1)`
- **ctor** `stringSize(this.trailId)`
- **ctor** `stringSize(this.targetNodeName)`
- **ctor** `stringTooLong("TrailId", trailIdLen, 4096000)`
- **ctor** `stringTooLong("TargetNodeName", targetNodeNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.fixedRotation ? 1 : 0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.trailId, 4096000)`
- **ctor** `writeVarString(buf, this.targetNodeName, 4096000)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

