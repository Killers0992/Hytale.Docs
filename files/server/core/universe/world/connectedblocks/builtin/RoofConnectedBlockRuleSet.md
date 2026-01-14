# server/core/universe/world/connectedblocks/builtin/RoofConnectedBlockRuleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/builtin/RoofConnectedBlockRuleSet.java`

## Types

### class `RoofConnectedBlockRuleSet`

```java
public class RoofConnectedBlockRuleSet extends ConnectedBlockRuleSet /* */ implements StairLikeConnectedBlockRuleSet /* */ implements StairLikeConnectedBlockRuleSet /* */
```

#### Fields

- `Vector3i aboveCoordinate`
- `StairConnectedBlockRuleSet.StairConnection backConnection`
- `boolean backConnection`
- `ObjectIntPair<StairConnectedBlockRuleSet.StairType> backStair`
- `int belowBlockId`
- `int belowBlockRotation`
- `BlockType belowBlockType`
- `Vector3i belowCoordinate`
- `Vector3i belowCoordinate`
- `int blockId`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `BuilderCodec<RoofConnectedBlockRuleSet> CODEC`  
  _final_
- `Rotation currentPitch`
- `RotationTuple currentRotation`
- `RotationTuple currentRotation`
- `Rotation currentYaw`
- `Rotation currentYaw`
- `Vector3i[] directions`
- `StairConnectedBlockRuleSet.StairType existingStairType`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `StairConnectedBlockRuleSet.StairConnection frontConnection`
- `StairConnectedBlockRuleSet hollow`  
  _private_
- `boolean hollow`
- `BlockType hollowBlockType`
- `int i`
- `int i`
- `boolean leftConnection`
- `ObjectIntPair<StairConnectedBlockRuleSet.StairType> leftStair`
- `String materialName`  
  _private_
- `Vector3i mutablePos`
- `Vector3i mutablePos`
- `Vector3i mutablePos`
- `int newWidth`
- `return null`
- `return null`
- `return null`
- `return null`
- `int otherBlockId`
- `int otherFiller`
- `StairConnectedBlockRuleSet.StairType otherStairType`
- `ConnectedBlockRuleSet packet`
- `return packet`
- `int previousWidth`
- `StairConnectedBlockRuleSet regular`  
  _private_
- `BlockType regularBlockType`
- `StairConnectedBlockRuleSet.StairType regularStairType`
- `return regularStairType`
- `int requiredFiller`
- `ConnectedBlocksUtil.ConnectedBlockResult result`
- `StairConnectedBlockRuleSet.StairConnection resultingConnection`
- `StairConnectedBlockRuleSet.StairConnection resultingConnection`
- `StairConnectedBlockRuleSet.StairType resultingStair`
- `return resultingStair`
- `boolean rightConnection`
- `ObjectIntPair<StairConnectedBlockRuleSet.StairType> rightStair`
- `com.hypixel.hytale.protocol.RoofConnectedBlockRuleSet roofPacket`
- `ObjectIntPair<StairConnectedBlockRuleSet.StairType> stair`
- `RotationTuple stairRotation`
- `StairConnectedBlockRuleSet.StairType stairType`
- `BlockFaceSupport[] support`
- `BlockFaceSupport[]> supporting`
- `Rotation targetYaw`
- `ConnectedBlockOutput topper`  
  _private_
- `boolean topper`
- `BlockType topperBlockType`
- `return true`
- `boolean upsideDown`
- `boolean valid`
- `boolean valid`
- `boolean valid`
- `return valid`
- `int width`  
  _private_
- `Rotation yaw`
- `Rotation yaw`
- `Rotation[] yawOffsets`

#### Methods / Constructors

- **ctor** `add(0, 1, 0)`
- **ctor** `add(0, -1, 0)`
- **ctor** `add(coordinate.x, coordinate.y, coordinate.z)`
- **ctor** `add(coordinate.x, coordinate.y, coordinate.z)`
- **ctor** `add(coordinate.x, coordinate.y, coordinate.z)`
- **ctor** `add(coordinate.x, coordinate.y, coordinate.z)`
- **ctor** `add(coordinate.x, coordinate.y, coordinate.z)`
- **ctor** `add(yawOffset)`
- **ctor** `add(0, -1, 0)`
- **ctor** `assign(directions[i])`
- **ctor** `build()`
- **method** `boolean canBeTopper(World world, Vector3i coordinate, StairLikeConnectedBlockRuleSet currentRuleSet, RotationTuple rotation, Vector3i mutablePos)`  
  _static_
- **ctor** `canBeTopper(world, belowCoordinate, this, currentRotation, mutablePos)`
- **method** `new ConnectedBlockRuleSet()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `first()`
- **ctor** `flip()`
- **ctor** `for(int i = 0; i < width - 1; i++)`
- **ctor** `for(int i = 0; i < directions.length; i++)`
- **ctor** `get(rotation)`
- **ctor** `get(BlockFace.UP)`
- **ctor** `get(rotation)`
- **ctor** `getAsset(belowBlockId)`
- **ctor** `getAsset(this.topper.blockTypeKey)`
- **ctor** `getBlock(mutablePos)`
- **ctor** `getBlock(coordinate.x, coordinate.y - 1, coordinate.z)`
- **method** `StairConnectedBlockRuleSet.StairType getConnectedBlockStairType(World world, Vector3i coordinate, StairLikeConnectedBlockRuleSet currentRuleSet, int blockId, int rotation, int width)`  
  _static_
- **ctor** `getConnectedBlockStairType(world, coordinate, this, blockId, rotation, this.width)`
- **method** `Optional<ConnectedBlocksUtil.ConnectedBlockResult> getConnectedBlockType(World world, Vector3i coordinate, BlockType blockType, int rotation, Vector3i placementNormal, boolean isPlacement)`  
  _public_
- **ctor** `getCornerConnection(world, currentRuleSet, coordinate, mutablePos, rotation, currentYaw, upsideDown, width)`
- **ctor** `getFiller(mutablePos.x, mutablePos.y, mutablePos.z)`
- **ctor** `getIndex(this.topper.blockTypeKey)`
- **ctor** `getInvertedCornerConnection(world, currentRuleSet, coordinate, mutablePos, currentYaw, upsideDown)`
- **method** `String getMaterialName()`  
  _public_
- **ctor** `getRotationIndex(coordinate.x, coordinate.y - 1, coordinate.z)`
- **ctor** `getStairBlockType(stairType)`
- **ctor** `getStairBlockType(stairType)`
- **ctor** `getStairType(true)`
- **ctor** `getStairType(false)`
- **ctor** `getStairType(true)`
- **ctor** `getStairType(false)`
- **method** `StairConnectedBlockRuleSet.StairType getStairType(int blockId)`  
  _public_
- **ctor** `getStairType(blockId)`
- **ctor** `getStairType(blockId)`
- **ctor** `getSupporting(belowBlockRotation)`
- **ctor** `getValleyConnection(world, aboveCoordinate, currentRuleSet, currentRotation, mutablePos, false, width)`
- **ctor** `getValleyConnection(world, belowCoordinate, currentRuleSet, currentRotation, mutablePos, true, width)`
- **method** `StairConnectedBlockRuleSet.StairConnection getValleyConnection(World world, Vector3i coordinate, StairLikeConnectedBlockRuleSet currentRuleSet, RotationTuple rotation, Vector3i mutablePos, boolean reverse, int width)`  
  _static_
- **ctor** `if(upsideDown)`
- **ctor** `if(frontConnection != null)`
- **ctor** `if(valid)`
- **ctor** `if(backConnection != null)`
- **ctor** `if(valid)`
- **ctor** `if(resultingStair == StairConnectedBlockRuleSet.StairType.STRAIGHT)`
- **ctor** `if(resultingConnection != null)`
- **ctor** `if(resultingStair == StairConnectedBlockRuleSet.StairType.STRAIGHT)`
- **ctor** `if(resultingConnection != null)`
- **ctor** `if(upsideDown)`
- **ctor** `if(chunk != null)`
- **ctor** `if(backStair == null)`
- **ctor** `if(!backConnection)`
- **ctor** `if(leftConnection == rightConnection)`
- **ctor** `if(otherStair == null)`
- **ctor** `if(belowBlockType != null)`
- **ctor** `if(supporting != null)`
- **ctor** `if(this.topper != null && stairType == StairConnectedBlockRuleSet.StairType.STRAIGHT)`
- **ctor** `if(topper)`
- **ctor** `if(topperBlockType != null)`
- **ctor** `if(this.hollow != null && hollow)`
- **ctor** `if(hollowBlockType != null)`
- **ctor** `if(regularBlockType != null)`
- **ctor** `if(this.regular != null && this.width > 0)`
- **ctor** `if(existingStairType != null && existingStairType != StairConnectedBlockRuleSet.StairType.STRAIGHT)`
- **ctor** `if(newWidth != previousWidth)`
- **ctor** `if(this.regular != null)`
- **ctor** `if(this.hollow != null)`
- **ctor** `if(this.topper != null)`
- **ctor** `if(regularStairType != null)`
- **ctor** `if(this.hollow != null)`
- **ctor** `if(this.regular != null)`
- **ctor** `if(this.hollow != null)`
- **ctor** `if(this.topper != null)`
- **method** `boolean isTopperConnectionCompatible(RotationTuple rotation, ObjectIntPair<StairConnectedBlockRuleSet.StairType> otherStair, Rotation yawOffset)`  
  _static_
- **ctor** `isValleyConnectionCompatible(rotation, backStair, Rotation.None, false)`
- **ctor** `isValleyConnectionCompatible(rotation, leftStair, Rotation.Ninety, false)`
- **ctor** `isValleyConnectionCompatible(rotation, rightStair, Rotation.TwoSeventy, false)`
- **method** `return isValleyConnectionCompatible(rotation, otherStair, yawOffset, true)`
- **method** `boolean isValleyConnectionCompatible(RotationTuple rotation, ObjectIntPair<StairConnectedBlockRuleSet.StairType> otherStair, Rotation yawOffset, boolean inverted)`  
  _static_
- **ctor** `isWidthFulfilled(world, coordinate, mutablePos, frontConnection, currentYaw, blockId, width)`
- **ctor** `isWidthFulfilled(world, coordinate, mutablePos, backConnection, currentYaw, blockId, width)`
- **method** `boolean isWidthFulfilled(World world, Vector3i coordinate, Vector3i mutablePos, StairConnectedBlockRuleSet.StairConnection backConnection, Rotation currentYaw, int blockId, int width)`  
  _static_
- **ctor** `of(result)`
- **method** `boolean onlyUpdateOnPlacement()`  
  _public_
- **ctor** `pack(mutablePos.x, mutablePos.y, mutablePos.z)`
- **ctor** `pitch()`
- **ctor** `resolve(baseBlockType, assetMap)`
- **ctor** `RoofConnectedBlockRuleSet()`
- **ctor** `rotateY(mutablePos, mutablePos)`
- **ctor** `rotateY(mutablePos, mutablePos)`
- **ctor** `rotateY(mutablePos, mutablePos)`
- **ctor** `rotateY(mutablePos, mutablePos)`
- **ctor** `rotateY(mutablePos, mutablePos)`
- **ctor** `rotateY(mutablePos, mutablePos)`
- **ctor** `scale(i + 1)`
- **ctor** `scale(width)`
- **ctor** `scale(width)`
- **ctor** `scale(width)`
- **ctor** `scale(previousWidth)`
- **ctor** `switch(resultingStair)`
- **method** `ConnectedBlockRuleSet toPacket(BlockTypeAssetMap<String, BlockType> assetMap)`  
  _public_
- **ctor** `toProtocol(assetMap)`
- **ctor** `toProtocol(assetMap)`
- **method** `void updateCachedBlockTypes(BlockType baseBlockType, BlockTypeAssetMap<String, BlockType> assetMap)`  
  _public_
- **ctor** `updateCachedBlockTypes(baseBlockType, assetMap)`
- **ctor** `updateCachedBlockTypes(baseBlockType, assetMap)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **ctor** `yaw()`
- **ctor** `yaw()`
- **ctor** `yaw()`
- **ctor** `yaw()`

