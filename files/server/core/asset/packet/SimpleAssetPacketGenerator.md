# server/core/asset/packet/SimpleAssetPacketGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/packet/SimpleAssetPacketGenerator.java`

## Types

### class `SimpleAssetPacketGenerator`

```java
abstract class SimpleAssetPacketGenerator extends JsonAssetWithMap<K, M>, M extends AssetMap<K, T>> /* */ extends AssetPacketGenerator<K, T, M> /* */
```

#### Methods / Constructors

- **method** `Packet generateInitPacket(M paramM, Map<K, T> paramMap)`  
  _abstract_
- **method** `Packet generateRemovePacket(M assetMap, Set<K> removed, @Nonnull AssetUpdateQuery query)`  
  _public_
- **method** `return generateRemovePacket(assetMap, removed)`
- **method** `Packet generateRemovePacket(M paramM, Set<K> paramSet)`  
  _abstract_
- **method** `Packet generateUpdatePacket(M assetMap, Map<K, T> loadedAssets, @Nonnull AssetUpdateQuery query)`  
  _public_
- **method** `return generateUpdatePacket(assetMap, loadedAssets)`
- **method** `Packet generateUpdatePacket(M paramM, Map<K, T> paramMap)`  
  _abstract_

