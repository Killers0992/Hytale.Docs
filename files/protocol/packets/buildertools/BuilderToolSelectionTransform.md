# protocol/packets/buildertools/BuilderToolSelectionTransform.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolSelectionTransform.java`

## Types

### class `BuilderToolSelectionTransform`

```java
public class BuilderToolSelectionTransform implements Packet
```

#### Fields

- `boolean applyTransformationToSelectionMinMax`  
  _public_
- `int arrLen`
- `BuilderToolSelectionTransform copy`
- `return copy`
- `boolean cutOriginal`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `BlockPosition initialPastePointForClipboardPaste`  
  _public_
- `Vector3f initialRotationOrigin`  
  _public_
- `BlockPosition initialSelectionMax`  
  _public_
- `BlockPosition initialSelectionMin`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `boolean isExitingTransformMode`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BuilderToolSelectionTransform obj`
- `return obj`
- `BuilderToolSelectionTransform other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `float[] transformationMatrix`  
  _public_
- `int transformationMatrixCount`
- `< transformationMatrixCount`
- `int transformationMatrixCount`
- `int transformationMatrixVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("TransformationMatrix", transformationMatrixCount, 4096000)`
- **ctor** `arrayTooLong("TransformationMatrix", this.transformationMatrix.length, 4096000)`
- **method** `public BuilderToolSelectionTransform(@Nullable float[] transformationMatrix, @Nullable BlockPosition initialSelectionMin, @Nullable BlockPosition initialSelectionMax, @Nullable Vector3f initialRotationOrigin, boolean cutOriginal, boolean applyTransformationToSelectionMinMax, boolean isExitingTransformMode, @Nullable BlockPosition initialPastePointForClipboardPaste)`
- **method** `public BuilderToolSelectionTransform()`
- **method** `public BuilderToolSelectionTransform(@Nonnull BuilderToolSelectionTransform other)`
- **method** `new BuilderToolSelectionTransform()`
- **method** `new BuilderToolSelectionTransform()`
- **method** `BuilderToolSelectionTransform clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolSelectionTransform deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **ctor** `deserialize(buf, offset + 25)`
- **ctor** `deserialize(buf, offset + 40)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 52 bytes")`
- **ctor** `error("Invalid array count for TransformationMatrix")`
- **ctor** `error("TransformationMatrix exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading TransformationMatrix")`
- **ctor** `for(int i = 0; i < transformationMatrixCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(pos + i * 4)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.transformationMatrix)`
- **ctor** `hashCode(this.initialSelectionMin)`
- **ctor** `hashCode(this.initialSelectionMax)`
- **ctor** `hashCode(this.initialRotationOrigin)`
- **ctor** `hashCode(this.cutOriginal)`
- **ctor** `hashCode(this.applyTransformationToSelectionMinMax)`
- **ctor** `hashCode(this.isExitingTransformMode)`
- **ctor** `hashCode(this.initialPastePointForClipboardPaste)`
- **ctor** `if(this.initialSelectionMin != null)`
- **ctor** `if(this.initialSelectionMax != null)`
- **ctor** `if(this.initialRotationOrigin != null)`
- **ctor** `if(this.initialPastePointForClipboardPaste != null)`
- **ctor** `if(this.transformationMatrix != null)`
- **ctor** `if(transformationMatrixCount < 0)`
- **ctor** `if(transformationMatrixCount > 4096000)`
- **ctor** `if(obj instanceof BuilderToolSelectionTransform)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("TransformationMatrix", transformationMatrixCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `size(transformationMatrixCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.transformationMatrix.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.cutOriginal ? 1 : 0)`
- **ctor** `writeByte(this.applyTransformationToSelectionMinMax ? 1 : 0)`
- **ctor** `writeByte(this.isExitingTransformMode ? 1 : 0)`
- **ctor** `writeFloatLE(item)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

