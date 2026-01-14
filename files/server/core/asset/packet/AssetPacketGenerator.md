# server/core/asset/packet/AssetPacketGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/packet/AssetPacketGenerator.java`
- **Package:** `com.hypixel.hytale.server.core.asset.packet`

## Imports

- `com.hypixel.hytale.assetstore.AssetMap`
- `com.hypixel.hytale.assetstore.AssetUpdateQuery`
- `com.hypixel.hytale.assetstore.map.JsonAssetWithMap`
- `com.hypixel.hytale.protocol.Packet`
- `java.util.Map`
- `java.util.Set`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### class `AssetPacketGenerator`

```java
abstract class AssetPacketGenerator extends JsonAssetWithMap<K, M>, M
```

#### Methods / Constructors

- **method** `Packet generateInitPacket(M paramM, Map<K, T> paramMap)`  
  _abstract_
- **method** `Packet generateRemovePacket(M paramM, Set<K> paramSet, @Nonnull AssetUpdateQuery paramAssetUpdateQuery)`  
  _abstract_
- **method** `Packet generateUpdatePacket(M paramM, Map<K, T> paramMap, @Nonnull AssetUpdateQuery paramAssetUpdateQuery)`  
  _abstract_

