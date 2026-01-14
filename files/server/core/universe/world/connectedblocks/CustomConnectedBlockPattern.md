# server/core/universe/world/connectedblocks/CustomConnectedBlockPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/CustomConnectedBlockPattern.java`

## Types

### class `CustomConnectedBlockPattern`

```java
public class CustomConnectedBlockPattern extends CustomTemplateConnectedBlockPattern /* */
```

#### Fields

- `Vector3i adjustedDirectionOfPattern`
- `ConnectedBlockPatternRule.AdjacentSide[] arrayOfAdjacentSide`
- `byte b`
- `BlockType baseBlockTypeForFlip`
- `ConnectedBlockShape blockToCheckConnectedBlockShape`
- `String blockToCheckUnrotated`
- `BlockType blockTypeToCheckUnrotated`
- `BlockType checkingBlockType`
- `BlockType checkingBlockType`
- `CustomTemplateConnectedBlockRuleSet checkingConnectedBlockRuleSet`
- `CustomTemplateConnectedBlockRuleSet checkingConnectedBlockRuleSet`
- `ConnectedBlockRuleSet checkingRuleSet`
- `ConnectedBlockRuleSet checkingRuleSet`
- `CustomConnectedBlockTemplateAsset checkingTemplateAsset`
- `WorldChunk chunkIfLoaded`
- `BuilderCodec<CustomConnectedBlockPattern> CODEC`  
  _final_
- `boolean containsFaceTag`
- `Vector3i coordinateToTest`
- `int fillerToCheckUnrotated`
- `BlockFlipType flipType`
- `int i`
- `int index`
- `int index`
- `int j`
- `Rotation newYawMirrored`
- `Rotation newYawMirrored`
- `ConnectedBlockPatternRule.AdjacentSide normal`
- `boolean onlyOnPlacement`  
  _private_
- `boolean onlyOnUpdate`  
  _private_
- `boolean patternMatches`
- `PatternRotationDefinition patternRotationDefinition`  
  _private_
- `PatternRotationDefinition.MirrorAxis> patternTransform`
- `Random random`  
  _final_
- `boolean requireFaceTagsMatchingRoll`  
  _private_
- `BlockPattern resultBlockPattern`
- `BlockPattern.BlockEntry resultBlockTypeKey`
- `RotationTuple resultRotation`
- `PatternRotationDefinition.MirrorAxis>> rotations`
- `RotationTuple rotationToCheckUnrotated`
- `RotationTuple rotationTuple`
- `HashSet<String>> ruleFaceTags`
- `ConnectedBlockPatternRule[] rulesToMatch`  
  _private_
- `Set<String> shapeNames`
- `Set<String> shapeNames`
- `CustomConnectedBlockTemplateAsset shapeTemplate`
- `Rotation3D tempRotation`
- `Rotation3D totalRotation`
- `boolean transformRulesToOrientation`  
  _private_
- `Rotation yawToApplyAddReplacedBlockType`  
  _private_

#### Methods / Constructors

- **ctor** `add(tempRotation)`
- **ctor** `add(coordinate)`
- **ctor** `assign(rotationToCheckUnrotated)`
- **ctor** `build()`
- **method** `boolean checkPatternRuleAgainstBlockType(@Nonnull CustomTemplateConnectedBlockRuleSet placedRuleset, @Nonnull CustomConnectedBlockTemplateAsset template, @Nonnull String block, @Nonnull ConnectedBlockPatternRule rule, @Nonnull String blockToTest, RotationTuple rotationToCheckUnrotated, int fillerToCheckUnrotated)`  
  _static_
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `for(String shapeName : shapeNames)`
- **ctor** `for(String shapeName : shapeNames)`
- **ctor** `for(int i = 0; i < rotations.size()`
- **ctor** `for(ConnectedBlockPatternRule ruleToMatch : this.rulesToMatch)`
- **ctor** `get(shapeName)`
- **ctor** `get(i)`
- **ctor** `get(rotation)`
- **ctor** `get(shapeName)`
- **ctor** `getAsset(blockToTest)`
- **ctor** `getAsset(blockToTest)`
- **ctor** `getAsset(blockToCheckUnrotated)`
- **ctor** `getBlockFaceTags()`
- **ctor** `getConnectedBlockRuleSet()`
- **ctor** `getConnectedBlockRuleSet()`
- **method** `Optional<ConnectedBlocksUtil.ConnectedBlockResult> getConnectedBlockTypeKey(String shapeName, @Nonnull World world, @Nonnull Vector3i coordinate, @Nonnull CustomTemplateConnectedBlockRuleSet connectedBlockRuleset, @Nonnull BlockType blockType, int rotation, @Nonnull Vector3i placementNormal, boolean isPlacement)`  
  _public_
- **ctor** `getFiller(coordinateToTest.x, coordinateToTest.y, coordinateToTest.z)`
- **ctor** `getFlipType()`
- **ctor** `getId()`
- **ctor** `getIndex(blockToTest)`
- **ctor** `getIndex(blockToTest)`
- **ctor** `getPlacementNormals()`
- **ctor** `getRotation(coordinateToTest.x, coordinateToTest.y, coordinateToTest.z)`
- **ctor** `getRotations()`
- **ctor** `getShapesForBlockType(index)`
- **ctor** `getShapesForBlockType(index)`
- **ctor** `getShapeTemplateAsset()`
- **ctor** `getShapeTemplateAsset()`
- **ctor** `if(checkingRuleSet instanceof CustomTemplateConnectedBlockRuleSet)`
- **ctor** `if(checkingRuleSet instanceof CustomTemplateConnectedBlockRuleSet)`
- **ctor** `if(this.transformRulesToOrientation)`
- **ctor** `if(b < j)`
- **ctor** `if(!patternMatches)`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `isInclude()`
- **ctor** `nextBlockTypeKey(random)`
- **ctor** `of(tempRotation.rotationYaw, tempRotation.rotationPitch, tempRotation.rotationRoll)`
- **method** `new Random()`
- **ctor** `rotate(coordinateToTest, totalRotation.rotationYaw, totalRotation.rotationPitch, totalRotation.rotationRoll)`
- **ctor** `rotateX(fillerToCheckUnrotated)`
- **ctor** `rotateY(fillerToCheckUnrotated)`
- **ctor** `rotateY(fillerToCheckUnrotated)`
- **ctor** `rotateY(fillerToCheckUnrotated)`
- **method** `new Rotation3D(Rotation.None, Rotation.None, Rotation.None)`
- **method** `new Rotation3D(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `subtract(totalRotation)`
- **method** `new Vector3i()`
- **ctor** `while(true)`

