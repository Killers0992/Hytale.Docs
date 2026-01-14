# builtin/adventure/camera/asset/viewbobbing/ViewBobbingPacketGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/viewbobbing/ViewBobbingPacketGenerator.java`

## Types

### class `ViewBobbingPacketGenerator`

```java
public class ViewBobbingPacketGenerator extends SimpleAssetPacketGenerator<MovementType, ViewBobbing, AssetMap<MovementType, ViewBobbing>> /* */
```

#### Fields

- `UpdateViewBobbing packet`
- `UpdateViewBobbing packet`

#### Methods / Constructors

- **ctor** `for(MovementType type : removed)`
- **method** `Packet generateInitPacket(AssetMap<MovementType, ViewBobbing> assetMap, @Nonnull Map<MovementType, ViewBobbing> assets)`  
  _public_
- **method** `Packet generateRemovePacket(AssetMap<MovementType, ViewBobbing> assetMap, @Nonnull Set<MovementType> removed)`  
  _protected_
- **method** `Packet generateUpdatePacket(AssetMap<MovementType, ViewBobbing> assetMap, @Nonnull Map<MovementType, ViewBobbing> loadedAssets)`  
  _protected_
- **ctor** `put(type, null)`
- **method** `return toCachedPacket(UpdateType.Init, assets)`
- **method** `return toCachedPacket(UpdateType.AddOrUpdate, loadedAssets)`
- **method** `Packet toCachedPacket(UpdateType type, @Nonnull Map<MovementType, ViewBobbing> assets)`  
  _static_
- **method** `new UpdateViewBobbing()`
- **method** `new UpdateViewBobbing()`

