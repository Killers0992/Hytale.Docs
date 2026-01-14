# server/core/asset/type/buildertool/config/BrushData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/buildertool/config/BrushData.java`

## Types

### class `BrushData`

```java
public class BrushData implements NetworkSerializable<BuilderToolBrushData> /* */
```

#### Fields

- `BoolArg capped`  
  _protected_
- `boolean capped`  
  _private_
- `String CAPPED_DOC`  
  _final_
- `String CAPPED_KEY`  
  _final_
- `BuilderCodec<BrushData> CODEC`  
  _final_
- `Codec<Values> CODEC`  
  _final_
- `BrushData DEFAULT`  
  _final_
- `int DEFAULT_FAVORITE_MATERIALS_CAPACITY`  
  _final_
- `int DEFAULT_HEIGHT`  
  _final_
- `int DEFAULT_WIDTH`  
  _final_
- `String FAVORITE_MATERIALS_DOC`  
  _final_
- `String FAVORITE_MATERIALS_KEY`  
  _final_
- `BlockArg[] favoriteMaterials`  
  _protected_
- `BlockPattern[] favoriteMaterials`  
  _private_
- `IntArg height`  
  _protected_
- `int height`  
  _private_
- `String HEIGHT_DOC`  
  _final_
- `String HEIGHT_KEY`  
  _final_
- `String INVERT_MASK_DOC`  
  _final_
- `String INVERT_MASK_KEY`  
  _final_
- `BoolArg invertMask`  
  _protected_
- `boolean invertMask`  
  _private_
- `MaskArg mask`  
  _protected_
- `BlockMask mask`  
  _private_
- `String MASK_ABOVE_DOC`  
  _final_
- `String MASK_ABOVE_KEY`  
  _final_
- `String MASK_ADJACENT_DOC`  
  _final_
- `String MASK_ADJACENT_KEY`  
  _final_
- `String MASK_BELOW_DOC`  
  _final_
- `String MASK_BELOW_KEY`  
  _final_
- `String MASK_COMMANDS_DOC`  
  _final_
- `String MASK_COMMANDS_KEY`  
  _final_
- `String MASK_DOC`  
  _final_
- `String MASK_KEY`  
  _final_
- `String MASK_NEIGHBOR_DOC`  
  _final_
- `String MASK_NEIGHBOR_KEY`  
  _final_
- `String MASK_NOT_DOC`  
  _final_
- `String MASK_NOT_KEY`  
  _final_
- `MaskArg maskAbove`  
  _protected_
- `BlockMask maskAbove`  
  _private_
- `MaskArg maskAdjacent`  
  _protected_
- `BlockMask maskAdjacent`  
  _private_
- `MaskArg maskBelow`  
  _protected_
- `BlockMask maskBelow`  
  _private_
- `StringArg[] maskCommands`  
  _protected_
- `String[] maskCommands`  
  _private_
- `MaskArg maskNeighbor`  
  _protected_
- `BlockMask maskNeighbor`  
  _private_
- `MaskArg maskNot`  
  _protected_
- `BlockMask maskNot`  
  _private_
- `BlockArg material`  
  _protected_
- `BlockPattern material`  
  _private_
- `String MATERIAL_DOC`  
  _final_
- `String MATERIAL_KEY`  
  _final_
- `String MIRROR_AXIS_DOC`  
  _final_
- `String MIRROR_AXIS_KEY`  
  _final_
- `BrushAxisArg mirrorAxis`  
  _protected_
- `BrushAxis mirrorAxis`  
  _private_
- `Pattern NEWLINES_PATTERN`  
  _final_
- `BrushOriginArg origin`  
  _protected_
- `BrushOrigin origin`  
  _private_
- `String ORIGIN_DOC`  
  _final_
- `String ORIGIN_KEY`  
  _final_
- `String ORIGIN_ROTATION_DOC`  
  _final_
- `String ORIGIN_ROTATION_KEY`  
  _final_
- `BoolArg originRotation`  
  _protected_
- `boolean originRotation`  
  _private_
- `BuilderToolBrushData packet`
- `return packet`
- `String ROTATION_ANGLE_DOC`  
  _final_
- `String ROTATION_ANGLE_KEY`  
  _final_
- `String ROTATION_AXIS_DOC`  
  _final_
- `String ROTATION_AXIS_KEY`  
  _final_
- `BrushRotationArg rotationAngle`  
  _protected_
- `Rotation rotationAngle`  
  _private_
- `BrushAxisArg rotationAxis`  
  _protected_
- `BrushAxis rotationAxis`  
  _private_
- `BrushShapeArg shape`  
  _protected_
- `BrushShape shape`  
  _private_
- `String SHAPE_DOC`  
  _final_
- `String SHAPE_KEY`  
  _final_
- `IntArg thickness`  
  _protected_
- `int thickness`  
  _private_
- `String THICKNESS_DOC`  
  _final_
- `String THICKNESS_KEY`  
  _final_
- `String USE_MASK_COMMANDS_DOC`  
  _final_
- `String USE_MASK_COMMANDS_KEY`  
  _final_
- `BoolArg useMaskCommands`  
  _protected_
- `boolean useMaskCommands`  
  _private_
- `IntArg width`  
  _protected_
- `int width`  
  _private_
- `String WIDTH_DOC`  
  _final_
- `String WIDTH_KEY`  
  _final_

#### Methods / Constructors

- **method** `new BlockArg(BlockPattern.EMPTY, true)`
- **method** `new BoolArg(false)`
- **method** `new BoolArg(false)`
- **method** `new BoolArg(false)`
- **method** `new BoolArg(false)`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **method** `new BrushAxisArg(BrushAxis.None)`
- **method** `new BrushAxisArg(BrushAxis.None)`
- **method** `new BrushData()`
- **method** `public BrushData(IntArg width, IntArg height, IntArg thickness, BoolArg capped, BrushShapeArg shape, BrushOriginArg origin, BoolArg originRotation, BrushAxisArg rotationAxis, BrushRotationArg rotationAngle, BrushAxisArg mirrorAxis, BlockArg material, BlockArg[] favoriteMaterials, MaskArg mask, MaskArg maskAbove, MaskArg maskNot, MaskArg maskBelow, MaskArg maskAdjacent, MaskArg maskNeighbor, StringArg[] maskCommands, BoolArg useMaskCommands)`
- **method** `protected BrushData()`
- **method** `new BrushOriginArg(BrushOrigin.Center)`
- **method** `new BrushRotationArg(Rotation.None)`
- **method** `new BrushShapeArg(BrushShape.Cube)`
- **ctor** `build()`
- **ctor** `build()`
- **method** `new BuilderToolBrushData()`
- **ctor** `compile("\\r?\\n")`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **ctor** `fromString(value)`
- **method** `BoolArg getCapped()`  
  _public_
- **method** `BlockArg[] getFavoriteMaterials()`  
  _public_
- **method** `BlockPattern[] getFavoriteMaterials()`  
  _public_
- **method** `IntArg getHeight()`  
  _public_
- **method** `int getHeight()`  
  _public_
- **method** `BoolArg getInvertMask()`  
  _public_
- **method** `MaskArg getMask()`  
  _public_
- **method** `BlockMask getMask()`  
  _public_
- **method** `MaskArg getMaskAbove()`  
  _public_
- **method** `BlockMask getMaskAbove()`  
  _public_
- **method** `MaskArg getMaskAdjacent()`  
  _public_
- **method** `BlockMask getMaskAdjacent()`  
  _public_
- **method** `MaskArg getMaskBelow()`  
  _public_
- **method** `BlockMask getMaskBelow()`  
  _public_
- **method** `StringArg[] getMaskCommands()`  
  _public_
- **method** `String[] getMaskCommands()`  
  _public_
- **method** `MaskArg getMaskNeighbor()`  
  _public_
- **method** `BlockMask getMaskNeighbor()`  
  _public_
- **method** `MaskArg getMaskNot()`  
  _public_
- **method** `BlockMask getMaskNot()`  
  _public_
- **method** `BlockArg getMaterial()`  
  _public_
- **method** `BlockPattern getMaterial()`  
  _public_
- **method** `BrushAxisArg getMirrorAxis()`  
  _public_
- **method** `BrushAxis getMirrorAxis()`  
  _public_
- **method** `BrushOriginArg getOrigin()`  
  _public_
- **method** `BrushOrigin getOrigin()`  
  _public_
- **method** `BoolArg getOriginRotation()`  
  _public_
- **method** `boolean getOriginRotation()`  
  _public_
- **method** `BlockMask[] getParsedMaskCommands()`  
  _public_
- **method** `BrushRotationArg getRotationAngle()`  
  _public_
- **method** `Rotation getRotationAngle()`  
  _public_
- **method** `BrushAxisArg getRotationAxis()`  
  _public_
- **method** `BrushAxis getRotationAxis()`  
  _public_
- **method** `BrushShapeArg getShape()`  
  _public_
- **method** `BrushShape getShape()`  
  _public_
- **method** `IntArg getThickness()`  
  _public_
- **method** `int getThickness()`  
  _public_
- **method** `BoolArg getUseMaskCommands()`  
  _public_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **method** `IntArg getWidth()`  
  _public_
- **method** `int getWidth()`  
  _public_
- **method** `new IntArg(5, 1, 100)`
- **method** `new IntArg(5, 1, 100)`
- **method** `new IntArg(0, 0, 100)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `boolean isCapped()`  
  _public_
- **method** `boolean shouldInvertMask()`  
  _public_
- **method** `boolean shouldUseMaskCommands()`  
  _public_
- **ctor** `split(value)`
- **ctor** `switch(id)`
- **ctor** `this(BrushData.DEFAULT)`
- **ctor** `toArray(x$0 -> new BlockPattern[x$0])`
- **ctor** `toArray(x$0 -> new BuilderToolBlockArg[x$0])`
- **ctor** `toArray(x$0 -> new BuilderToolStringArg[x$0])`
- **ctor** `toArray(x$0 -> new BlockPattern[x$0])`
- **ctor** `toArray(x$0 -> new String[x$0])`
- **ctor** `toArray(x$0 -> new BlockMask[x$0])`
- **ctor** `toBlockArgPacket()`
- **ctor** `toBoolArgPacket()`
- **ctor** `toBoolArgPacket()`
- **ctor** `toBoolArgPacket()`
- **ctor** `toBoolArgPacket()`
- **ctor** `toBrushAxisArgPacket()`
- **ctor** `toBrushAxisArgPacket()`
- **ctor** `toBrushOriginArgPacket()`
- **ctor** `toBrushShapeArgPacket()`
- **ctor** `toIntArgPacket()`
- **ctor** `toIntArgPacket()`
- **ctor** `toIntArgPacket()`
- **ctor** `toMaskArgPacket()`
- **ctor** `toMaskArgPacket()`
- **ctor** `toMaskArgPacket()`
- **ctor** `toMaskArgPacket()`
- **ctor** `toMaskArgPacket()`
- **ctor** `toMaskArgPacket()`
- **method** `BuilderToolBrushData toPacket()`  
  _public_
- **ctor** `toRotationArgPacket()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `void updateArgValue(@Nonnull Values brush, @Nonnull String id, @Nonnull String value)`  
  _public_
- **method** `protected Values()`
- **method** `public Values(@Nonnull BrushData brushData)`
- **method** `public Values(int width, int height, int thickness, boolean capped, BrushShape shape, BrushOrigin origin, boolean originRotation, BrushAxis rotationAxis, Rotation rotationAngle, BrushAxis mirrorAxis, BlockPattern material, BlockPattern[] favoriteMaterials, BlockMask mask, BlockMask maskAbove, BlockMask maskNot, BlockMask maskBelow, BlockMask maskAdjacent, BlockMask maskNeighbor, String[] maskCommands, boolean useMaskCommands)`

### class `Values`

```java
static class Values
```

#### Fields

- `boolean capped`  
  _private_
- `Codec<Values> CODEC`  
  _final_
- `BlockPattern[] favoriteMaterials`  
  _private_
- `int height`  
  _private_
- `boolean invertMask`  
  _private_
- `BlockMask mask`  
  _private_
- `BlockMask maskAbove`  
  _private_
- `BlockMask maskAdjacent`  
  _private_
- `BlockMask maskBelow`  
  _private_
- `String[] maskCommands`  
  _private_
- `BlockMask maskNeighbor`  
  _private_
- `BlockMask maskNot`  
  _private_
- `BlockPattern material`  
  _private_
- `BrushAxis mirrorAxis`  
  _private_
- `BrushOrigin origin`  
  _private_
- `boolean originRotation`  
  _private_
- `Rotation rotationAngle`  
  _private_
- `BrushAxis rotationAxis`  
  _private_
- `BrushShape shape`  
  _private_
- `int thickness`  
  _private_
- `boolean useMaskCommands`  
  _private_
- `int width`  
  _private_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `build()`
- **method** `BlockPattern[] getFavoriteMaterials()`  
  _public_
- **method** `int getHeight()`  
  _public_
- **method** `BlockMask getMask()`  
  _public_
- **method** `BlockMask getMaskAbove()`  
  _public_
- **method** `BlockMask getMaskAdjacent()`  
  _public_
- **method** `BlockMask getMaskBelow()`  
  _public_
- **method** `String[] getMaskCommands()`  
  _public_
- **method** `BlockMask getMaskNeighbor()`  
  _public_
- **method** `BlockMask getMaskNot()`  
  _public_
- **method** `BlockPattern getMaterial()`  
  _public_
- **method** `BrushAxis getMirrorAxis()`  
  _public_
- **method** `BrushOrigin getOrigin()`  
  _public_
- **method** `boolean getOriginRotation()`  
  _public_
- **method** `BlockMask[] getParsedMaskCommands()`  
  _public_
- **method** `Rotation getRotationAngle()`  
  _public_
- **method** `BrushAxis getRotationAxis()`  
  _public_
- **method** `BrushShape getShape()`  
  _public_
- **method** `int getThickness()`  
  _public_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **method** `int getWidth()`  
  _public_
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `boolean isCapped()`  
  _public_
- **method** `boolean shouldInvertMask()`  
  _public_
- **method** `boolean shouldUseMaskCommands()`  
  _public_
- **ctor** `this(BrushData.DEFAULT)`
- **ctor** `toArray(x$0 -> new BlockPattern[x$0])`
- **ctor** `toArray(x$0 -> new String[x$0])`
- **ctor** `toArray(x$0 -> new BlockMask[x$0])`
- **method** `String toString()`  
  _public_
- **method** `protected Values()`
- **method** `public Values(@Nonnull BrushData brushData)`
- **method** `public Values(int width, int height, int thickness, boolean capped, BrushShape shape, BrushOrigin origin, boolean originRotation, BrushAxis rotationAxis, Rotation rotationAngle, BrushAxis mirrorAxis, BlockPattern material, BlockPattern[] favoriteMaterials, BlockMask mask, BlockMask maskAbove, BlockMask maskNot, BlockMask maskBelow, BlockMask maskAdjacent, BlockMask maskNeighbor, String[] maskCommands, boolean useMaskCommands)`

