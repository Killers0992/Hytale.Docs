# builtin/hytalegenerator/assets/positionproviders/ListPositionProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/positionproviders/ListPositionProviderAsset.java`

## Types

### class `ListPositionProviderAsset`

```java
public class ListPositionProviderAsset extends PositionProviderAsset /* */
```

#### Fields

- `BuilderCodec<ListPositionProviderAsset> CODEC`  
  _final_
- `PositionAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `ArrayList<Vector3i> list`
- `Vector3i position`
- `PositionAsset[] positions`  
  _private_
- `int x`  
  _private_
- `int y`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **ctor** `add(position)`
- **ctor** `build()`
- **method** `PositionProvider build(@Nonnull PositionProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `for(PositionAsset asset : this.positions)`
- **ctor** `from3i(list)`
- **method** `String getId()`  
  _public_
- **ctor** `noPositionProvider()`
- **method** `new Vector3i(asset.x, asset.y, asset.z)`

### class `PositionAsset`

```java
static class PositionAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, PositionAsset>> /* */
```

#### Fields

- `PositionAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `int x`  
  _private_
- `int y`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_

