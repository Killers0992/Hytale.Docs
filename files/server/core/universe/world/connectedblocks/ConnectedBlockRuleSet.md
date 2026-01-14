# server/core/universe/world/connectedblocks/ConnectedBlockRuleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/ConnectedBlockRuleSet.java`

## Types

### class `ConnectedBlockRuleSet`

```java
abstract class ConnectedBlockRuleSet
```

#### Fields

- `CodecMapCodec<ConnectedBlockRuleSet> CODEC`  
  _final_
- `return null`

#### Methods / Constructors

- **method** `new CodecMapCodec("Type")`
- **method** `Optional<ConnectedBlocksUtil.ConnectedBlockResult> getConnectedBlockType(World paramWorld, Vector3i paramVector3i1, BlockType paramBlockType, int paramInt, Vector3i paramVector3i2, boolean paramBoolean)`  
  _abstract_
- **method** `boolean onlyUpdateOnPlacement()`  
  _abstract_
- **method** `com.hypixel.hytale.protocol.ConnectedBlockRuleSet toPacket(BlockTypeAssetMap<String, BlockType> assetMap)`  
  _public_
- **method** `void updateCachedBlockTypes(BlockType blockType, BlockTypeAssetMap<String, BlockType> assetMap)`  
  _public_

