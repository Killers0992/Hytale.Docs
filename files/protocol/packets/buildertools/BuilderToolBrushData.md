# protocol/packets/buildertools/BuilderToolBrushData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolBrushData.java`

## Types

### class `BuilderToolBrushData`

```java
public class BuilderToolBrushData
```

#### Fields

- `int arrLen`
- `< arrLen`
- `int arrLen`
- `< arrLen`
- `BuilderToolBoolArg capped`  
  _public_
- `BuilderToolBrushData copy`
- `return copy`
- `int elemPos`
- `int elemPos`
- `return false`
- `BuilderToolBlockArg[] favoriteMaterials`  
  _public_
- `int favoriteMaterialsCount`
- `< favoriteMaterialsCount`
- `int favoriteMaterialsCount`
- `< favoriteMaterialsCount`
- `int favoriteMaterialsOffset`
- `int favoriteMaterialsOffsetSlot`
- `int favoriteMaterialsSize`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int fieldOffset6`
- `int fieldOffset7`
- `int fieldOffset8`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `BuilderToolIntArg height`  
  _public_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `BuilderToolBoolArg invertMask`  
  _public_
- `BuilderToolMaskArg mask`  
  _public_
- `BuilderToolMaskArg maskAbove`  
  _public_
- `int maskAboveOffset`
- `int maskAboveOffsetSlot`
- `ValidationResult maskAboveResult`
- `BuilderToolMaskArg maskAdjacent`  
  _public_
- `int maskAdjacentOffset`
- `int maskAdjacentOffsetSlot`
- `ValidationResult maskAdjacentResult`
- `BuilderToolMaskArg maskBelow`  
  _public_
- `int maskBelowOffset`
- `int maskBelowOffsetSlot`
- `ValidationResult maskBelowResult`
- `BuilderToolStringArg[] maskCommands`  
  _public_
- `int maskCommandsCount`
- `< maskCommandsCount`
- `int maskCommandsCount`
- `< maskCommandsCount`
- `int maskCommandsOffset`
- `int maskCommandsOffsetSlot`
- `int maskCommandsSize`
- `BuilderToolMaskArg maskNeighbor`  
  _public_
- `int maskNeighborOffset`
- `int maskNeighborOffsetSlot`
- `ValidationResult maskNeighborResult`
- `BuilderToolMaskArg maskNot`  
  _public_
- `int maskNotOffset`
- `int maskNotOffsetSlot`
- `ValidationResult maskNotResult`
- `int maskOffset`
- `int maskOffsetSlot`
- `ValidationResult maskResult`
- `BuilderToolBlockArg material`  
  _public_
- `int materialOffset`
- `int materialOffsetSlot`
- `ValidationResult materialResult`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `BuilderToolBrushAxisArg mirrorAxis`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `BuilderToolBrushData obj`
- `return obj`
- `BuilderToolBrushOriginArg origin`  
  _public_
- `BuilderToolBoolArg originRotation`  
  _public_
- `BuilderToolBrushData other`
- `int pos`
- `int pos`
- `int pos`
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
- `int pos6`
- `int pos7`
- `int pos8`
- `int result`
- `return result`
- `BuilderToolRotationArg rotationAngle`  
  _public_
- `BuilderToolBrushAxisArg rotationAxis`  
  _public_
- `BuilderToolBrushShapeArg shape`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `ValidationResult structResult`
- `ValidationResult structResult`
- `BuilderToolIntArg thickness`  
  _public_
- `return true`
- `BuilderToolBoolArg useMaskCommands`  
  _public_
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
- `int varPos4`
- `int varPos5`
- `int varPos6`
- `int varPos7`
- `int varPos8`
- `BuilderToolIntArg width`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("FavoriteMaterials", favoriteMaterialsCount, 4096000)`
- **ctor** `arrayTooLong("MaskCommands", maskCommandsCount, 4096000)`
- **ctor** `arrayTooLong("FavoriteMaterials", this.favoriteMaterials.length, 4096000)`
- **ctor** `arrayTooLong("MaskCommands", this.maskCommands.length, 4096000)`
- **method** `public BuilderToolBrushData(@Nullable BuilderToolIntArg width, @Nullable BuilderToolIntArg height, @Nullable BuilderToolIntArg thickness, @Nullable BuilderToolBoolArg capped, @Nullable BuilderToolBrushShapeArg shape, @Nullable BuilderToolBrushOriginArg origin, @Nullable BuilderToolBoolArg originRotation, @Nullable BuilderToolBrushAxisArg rotationAxis, @Nullable BuilderToolRotationArg rotationAngle, @Nullable BuilderToolBrushAxisArg mirrorAxis, @Nullable BuilderToolBlockArg material, @Nullable BuilderToolBlockArg[] favoriteMaterials, @Nullable BuilderToolMaskArg mask, @Nullable BuilderToolMaskArg maskAbove, @Nullable BuilderToolMaskArg maskNot, @Nullable BuilderToolMaskArg maskBelow, @Nullable BuilderToolMaskArg maskAdjacent, @Nullable BuilderToolMaskArg maskNeighbor, @Nullable BuilderToolStringArg[] maskCommands, @Nullable BuilderToolBoolArg useMaskCommands, @Nullable BuilderToolBoolArg invertMask)`
- **method** `public BuilderToolBrushData()`
- **method** `public BuilderToolBrushData(@Nonnull BuilderToolBrushData other)`
- **method** `new BuilderToolBrushData()`
- **method** `new BuilderToolBrushData()`
- **method** `BuilderToolBrushData clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buf, pos6)`
- **ctor** `computeBytesConsumed(buf, pos7)`
- **ctor** `computeBytesConsumed(buf, pos8)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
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
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `BuilderToolBrushData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 3)`
- **ctor** `deserialize(buf, offset + 15)`
- **ctor** `deserialize(buf, offset + 27)`
- **ctor** `deserialize(buf, offset + 39)`
- **ctor** `deserialize(buf, offset + 40)`
- **ctor** `deserialize(buf, offset + 41)`
- **ctor** `deserialize(buf, offset + 42)`
- **ctor** `deserialize(buf, offset + 43)`
- **ctor** `deserialize(buf, offset + 44)`
- **ctor** `deserialize(buf, offset + 45)`
- **ctor** `deserialize(buf, offset + 46)`
- **ctor** `deserialize(buf, offset + 47)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos3)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `deserialize(buf, varPos5)`
- **ctor** `deserialize(buf, varPos6)`
- **ctor** `deserialize(buf, varPos7)`
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 84 bytes")`
- **ctor** `error("Invalid offset for Material")`
- **ctor** `error("Offset out of bounds for Material")`
- **ctor** `error("Invalid offset for FavoriteMaterials")`
- **ctor** `error("Offset out of bounds for FavoriteMaterials")`
- **ctor** `error("Invalid array count for FavoriteMaterials")`
- **ctor** `error("FavoriteMaterials exceeds max length 4096000")`
- **ctor** `error("Invalid offset for Mask")`
- **ctor** `error("Offset out of bounds for Mask")`
- **ctor** `error("Invalid offset for MaskAbove")`
- **ctor** `error("Offset out of bounds for MaskAbove")`
- **ctor** `error("Invalid offset for MaskNot")`
- **ctor** `error("Offset out of bounds for MaskNot")`
- **ctor** `error("Invalid offset for MaskBelow")`
- **ctor** `error("Offset out of bounds for MaskBelow")`
- **ctor** `error("Invalid offset for MaskAdjacent")`
- **ctor** `error("Offset out of bounds for MaskAdjacent")`
- **ctor** `error("Invalid offset for MaskNeighbor")`
- **ctor** `error("Offset out of bounds for MaskNeighbor")`
- **ctor** `error("Invalid offset for MaskCommands")`
- **ctor** `error("Offset out of bounds for MaskCommands")`
- **ctor** `error("Invalid array count for MaskCommands")`
- **ctor** `error("MaskCommands exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < favoriteMaterialsCount; i++)`
- **ctor** `for(int i = 0; i < maskCommandsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < favoriteMaterialsCount; i++)`
- **ctor** `for(int i = 0; i < maskCommandsCount; i++)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 52)`
- **ctor** `getIntLE(offset + 56)`
- **ctor** `getIntLE(offset + 60)`
- **ctor** `getIntLE(offset + 64)`
- **ctor** `getIntLE(offset + 68)`
- **ctor** `getIntLE(offset + 72)`
- **ctor** `getIntLE(offset + 76)`
- **ctor** `getIntLE(offset + 80)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 52)`
- **ctor** `getIntLE(offset + 56)`
- **ctor** `getIntLE(offset + 60)`
- **ctor** `getIntLE(offset + 64)`
- **ctor** `getIntLE(offset + 68)`
- **ctor** `getIntLE(offset + 72)`
- **ctor** `getIntLE(offset + 76)`
- **ctor** `getIntLE(offset + 80)`
- **ctor** `getIntLE(offset + 48)`
- **ctor** `getIntLE(offset + 52)`
- **ctor** `getIntLE(offset + 56)`
- **ctor** `getIntLE(offset + 60)`
- **ctor** `getIntLE(offset + 64)`
- **ctor** `getIntLE(offset + 68)`
- **ctor** `getIntLE(offset + 72)`
- **ctor** `getIntLE(offset + 76)`
- **ctor** `getIntLE(offset + 80)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.width)`
- **ctor** `hashCode(this.height)`
- **ctor** `hashCode(this.thickness)`
- **ctor** `hashCode(this.capped)`
- **ctor** `hashCode(this.shape)`
- **ctor** `hashCode(this.origin)`
- **ctor** `hashCode(this.originRotation)`
- **ctor** `hashCode(this.rotationAxis)`
- **ctor** `hashCode(this.rotationAngle)`
- **ctor** `hashCode(this.mirrorAxis)`
- **ctor** `hashCode(this.material)`
- **ctor** `hashCode(this.mask)`
- **ctor** `hashCode(this.maskAbove)`
- **ctor** `hashCode(this.maskNot)`
- **ctor** `hashCode(this.maskBelow)`
- **ctor** `hashCode(this.maskAdjacent)`
- **ctor** `hashCode(this.maskNeighbor)`
- **ctor** `hashCode(this.useMaskCommands)`
- **ctor** `hashCode(this.invertMask)`
- **ctor** `if(this.width != null)`
- **ctor** `if(this.height != null)`
- **ctor** `if(this.thickness != null)`
- **ctor** `if(this.capped != null)`
- **ctor** `if(this.shape != null)`
- **ctor** `if(this.origin != null)`
- **ctor** `if(this.originRotation != null)`
- **ctor** `if(this.rotationAxis != null)`
- **ctor** `if(this.rotationAngle != null)`
- **ctor** `if(this.mirrorAxis != null)`
- **ctor** `if(this.useMaskCommands != null)`
- **ctor** `if(this.invertMask != null)`
- **ctor** `if(this.material != null)`
- **ctor** `if(this.favoriteMaterials != null)`
- **ctor** `if(this.mask != null)`
- **ctor** `if(this.maskAbove != null)`
- **ctor** `if(this.maskNot != null)`
- **ctor** `if(this.maskBelow != null)`
- **ctor** `if(this.maskAdjacent != null)`
- **ctor** `if(this.maskNeighbor != null)`
- **ctor** `if(this.maskCommands != null)`
- **ctor** `if(this.favoriteMaterials != null)`
- **ctor** `if(this.maskCommands != null)`
- **ctor** `if(materialOffset < 0)`
- **ctor** `if(favoriteMaterialsOffset < 0)`
- **ctor** `if(favoriteMaterialsCount < 0)`
- **ctor** `if(favoriteMaterialsCount > 4096000)`
- **ctor** `if(maskOffset < 0)`
- **ctor** `if(maskAboveOffset < 0)`
- **ctor** `if(maskNotOffset < 0)`
- **ctor** `if(maskBelowOffset < 0)`
- **ctor** `if(maskAdjacentOffset < 0)`
- **ctor** `if(maskNeighborOffset < 0)`
- **ctor** `if(maskCommandsOffset < 0)`
- **ctor** `if(maskCommandsCount < 0)`
- **ctor** `if(maskCommandsCount > 4096000)`
- **ctor** `if(obj instanceof BuilderToolBrushData)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, varPos8)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buf, pos8)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("FavoriteMaterials", favoriteMaterialsCount)`
- **ctor** `negativeLength("MaskCommands", maskCommandsCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos8)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos8)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readBytes(buf, offset, 3)`
- **ctor** `readBytes(buf, offset, 3)`
- **ctor** `readBytes(buffer, offset, 3)`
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
- **ctor** `setIntLE(materialOffsetSlot, -1)`
- **ctor** `setIntLE(favoriteMaterialsOffsetSlot, -1)`
- **ctor** `setIntLE(maskOffsetSlot, -1)`
- **ctor** `setIntLE(maskAboveOffsetSlot, -1)`
- **ctor** `setIntLE(maskNotOffsetSlot, -1)`
- **ctor** `setIntLE(maskBelowOffsetSlot, -1)`
- **ctor** `setIntLE(maskAdjacentOffsetSlot, -1)`
- **ctor** `setIntLE(maskNeighborOffsetSlot, -1)`
- **ctor** `setIntLE(maskCommandsOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.favoriteMaterials.length)`
- **ctor** `write(buf, this.maskCommands.length)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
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
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`
- **ctor** `writeZero(1)`

