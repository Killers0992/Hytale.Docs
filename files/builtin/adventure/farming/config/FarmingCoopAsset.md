# builtin/adventure/farming/config/FarmingCoopAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/FarmingCoopAsset.java`

## Types

### class `FarmingCoopAsset`

```java
public class FarmingCoopAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, FarmingCoopAsset>> /* */
```

#### Fields

- `String[] acceptedNpcGroupIds`  
  _protected_
- `int[] acceptedNpcGroupIndexes`  
  _protected_
- `FarmingCoopAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `int assetIdx`
- `boolean captureWildNPCsInRange`  
  _protected_
- `FarmingCoopAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `int i`
- `String id`  
  _protected_
- `int maxResidents`  
  _protected_
- `String> produceDrops`
- `IntRange residentRoamTime`  
  _protected_
- `Vector3d residentSpawnOffset`  
  _protected_
- `float wildCaptureRadius`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(captureData -> { if (captureData.acceptedNpcGroupIds != null)`
- **ctor** `build()`
- **ctor** `emptyMap()`
- **method** `public FarmingCoopAsset(String id)`
- **method** `public FarmingCoopAsset()`
- **ctor** `for(int i = 0; i < captureData.acceptedNpcGroupIds.length; i++)`
- **method** `int[] getAcceptedNpcGroupIndexes()`  
  _public_
- **method** `FarmingCoopAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `FarmingCoopAsset>> getAssetStore()`
- **ctor** `getAssetStore(FarmingCoopAsset.class)`
- **method** `boolean getCaptureWildNPCsInRange()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(captureData.acceptedNpcGroupIds[i])`
- **method** `int getMaxResidents()`  
  _public_
- **method** `String> getProduceDrops()`
- **method** `IntRange getResidentRoamTime()`  
  _public_
- **method** `Vector3d getResidentSpawnOffset()`  
  _public_
- **method** `float getWildCaptureRadius()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3d()`

