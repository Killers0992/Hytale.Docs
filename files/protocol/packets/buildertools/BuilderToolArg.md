# protocol/packets/buildertools/BuilderToolArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolArg.java`

## Types

### class `BuilderToolArg`

```java
public class BuilderToolArg
```

#### Fields

- `BuilderToolArgType argType`  
  _public_
- `BuilderToolBlockArg blockArg`  
  _public_
- `int blockArgOffset`
- `int blockArgOffsetSlot`
- `ValidationResult blockArgResult`
- `BuilderToolBoolArg boolArg`  
  _public_
- `BuilderToolBrushAxisArg brushAxisArg`  
  _public_
- `BuilderToolBrushOriginArg brushOriginArg`  
  _public_
- `BuilderToolBrushShapeArg brushShapeArg`  
  _public_
- `BuilderToolArg copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `BuilderToolFloatArg floatArg`  
  _public_
- `BuilderToolIntArg intArg`  
  _public_
- `BuilderToolMaskArg maskArg`  
  _public_
- `int maskArgOffset`
- `int maskArgOffsetSlot`
- `ValidationResult maskArgResult`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `BuilderToolArg obj`
- `return obj`
- `BuilderToolOptionArg optionArg`  
  _public_
- `int optionArgOffset`
- `int optionArgOffsetSlot`
- `ValidationResult optionArgResult`
- `BuilderToolArg other`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `boolean required`  
  _public_
- `BuilderToolRotationArg rotationArg`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `BuilderToolStringArg stringArg`  
  _public_
- `int stringArgOffset`
- `int stringArgOffsetSlot`
- `ValidationResult stringArgResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`

#### Methods / Constructors

- **method** `public BuilderToolArg(boolean required, @Nonnull BuilderToolArgType argType, @Nullable BuilderToolBoolArg boolArg, @Nullable BuilderToolFloatArg floatArg, @Nullable BuilderToolIntArg intArg, @Nullable BuilderToolStringArg stringArg, @Nullable BuilderToolBlockArg blockArg, @Nullable BuilderToolMaskArg maskArg, @Nullable BuilderToolBrushShapeArg brushShapeArg, @Nullable BuilderToolBrushOriginArg brushOriginArg, @Nullable BuilderToolBrushAxisArg brushAxisArg, @Nullable BuilderToolRotationArg rotationArg, @Nullable BuilderToolOptionArg optionArg)`
- **method** `public BuilderToolArg(@Nonnull BuilderToolArg other)`
- **method** `new BuilderToolArg()`
- **method** `new BuilderToolArg()`
- **method** `public BuilderToolArg()`
- **method** `BuilderToolArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `BuilderToolArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 4)`
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 17)`
- **ctor** `deserialize(buf, offset + 29)`
- **ctor** `deserialize(buf, offset + 30)`
- **ctor** `deserialize(buf, offset + 31)`
- **ctor** `deserialize(buf, offset + 32)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos3)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 49 bytes")`
- **ctor** `error("Invalid offset for StringArg")`
- **ctor** `error("Offset out of bounds for StringArg")`
- **ctor** `error("Invalid offset for BlockArg")`
- **ctor** `error("Offset out of bounds for BlockArg")`
- **ctor** `error("Invalid offset for MaskArg")`
- **ctor** `error("Offset out of bounds for MaskArg")`
- **ctor** `error("Invalid offset for OptionArg")`
- **ctor** `error("Offset out of bounds for OptionArg")`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **ctor** `getIntLE(offset + 33)`
- **ctor** `getIntLE(offset + 37)`
- **ctor** `getIntLE(offset + 41)`
- **ctor** `getIntLE(offset + 45)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.boolArg != null)`
- **ctor** `if(this.floatArg != null)`
- **ctor** `if(this.intArg != null)`
- **ctor** `if(this.brushShapeArg != null)`
- **ctor** `if(this.brushOriginArg != null)`
- **ctor** `if(this.brushAxisArg != null)`
- **ctor** `if(this.rotationArg != null)`
- **ctor** `if(this.stringArg != null)`
- **ctor** `if(this.blockArg != null)`
- **ctor** `if(this.maskArg != null)`
- **ctor** `if(this.optionArg != null)`
- **ctor** `if(stringArgOffset < 0)`
- **ctor** `if(blockArgOffset < 0)`
- **ctor** `if(maskArgOffset < 0)`
- **ctor** `if(optionArgOffset < 0)`
- **ctor** `if(obj instanceof BuilderToolArg)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buffer, offset, 2)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(stringArgOffsetSlot, -1)`
- **ctor** `setIntLE(blockArgOffsetSlot, -1)`
- **ctor** `setIntLE(maskArgOffsetSlot, -1)`
- **ctor** `setIntLE(optionArgOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(this.required ? 1 : 0)`
- **ctor** `writeBytes(nullBits)`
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
- **ctor** `writeZero(1)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`

