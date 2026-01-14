# builtin/hytalegenerator/assets/scanners/ScannerAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/scanners/ScannerAsset.java`

## Types

### class `ScannerAsset`

```java
abstract class ScannerAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, ScannerAsset>>
```

#### Fields

- `BuilderCodec<ScannerAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `ScannerAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `ScannerAsset> exportedNodes`
- `String exportName`  
  _private_
- `String id`  
  _private_
- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `boolean skip`  
  _private_

#### Methods / Constructors

- **method** `new Argument(argument.parentSeed, argument.referenceBundle)`
- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `Argument argumentFrom(@Nonnull PropAsset.Argument argument)`  
  _static_
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `Scanner build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `get(name)`
- **method** `ScannerAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `info("Exported Scanner asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `put(asset.exportName, asset)`
- **method** `boolean skip()`  
  _public_
- **ctor** `warning("Duplicate export name for asset: " + asset.exportName)`

### class `Argument`

```java
static class Argument
```

#### Fields

- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle)`
- **method** `public Argument(@Nonnull Argument argument)`

