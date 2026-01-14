# builtin/hytalegenerator/assets/density/DensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/DensityAsset.java`

## Types

### class `DensityAsset`

```java
abstract class DensityAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, DensityAsset>>, Cleanable
```

#### Fields

- `BuilderCodec<DensityAsset> ABSTRACT_CODEC`  
  _final_
- `DensityAsset asset`  
  _public_
- `Density builtInstance`  
  _public_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `DensityAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DensityAsset[] EMPTY_INPUTS`  
  _final_
- `Exported exported`
- `ExportedDensityAsset exportedAsset`
- `Exported> exportedNodes`
- `String exportName`  
  _protected_
- `int i`
- `String id`  
  _private_
- `DensityAsset[] inputs`  
  _private_
- `Density node`
- `return node`
- `ArrayList<Density> nodes`
- `return nodes`
- `Density[] nodes`
- `return nodes`
- `return null`
- `return null`
- `return null`
- `return null`
- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `boolean singleInstance`  
  _public_
- `boolean skip`  
  _private_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **ctor** `build(argument)`
- **ctor** `build(argument)`
- **ctor** `build(argument)`
- **ctor** `build(argument)`
- **method** `Density build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `Density buildFirstInput(@Nonnull Argument argument)`  
  _public_
- **method** `List<Density> buildInputs(@Nonnull Argument argument, boolean excludeSkipped)`  
  _public_
- **method** `Density[] buildInputsArray(@Nonnull Argument argument)`  
  _public_
- **method** `Density buildSecondInput(@Nonnull Argument argument)`  
  _public_
- **method** `Density buildWithInputs(@Nonnull Argument argument, @Nonnull Density[] inputs)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUpInputs()`
- **method** `void cleanUpInputs()`  
  _protected_
- **method** `new ConstantDensityAsset()`
- **method** `new Exported()`
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **method** `DensityAsset firstInput()`  
  _public_
- **ctor** `for(DensityAsset asset : this.inputs)`
- **ctor** `for(DensityAsset asset : this.inputs)`
- **method** `Argument from(@Nonnull VectorProviderAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull MaterialProviderAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull PropAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull PatternAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull PositionProviderAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull AssignmentsAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull WorldStructureAsset.Argument argument, @Nonnull ReferenceBundle referenceBundle)`  
  _static_
- **method** `Argument from(@Nonnull EnvironmentProviderAsset.Argument argument)`  
  _static_
- **method** `Argument from(@Nonnull TintProviderAsset.Argument argument)`  
  _static_
- **ctor** `get(name)`
- **method** `Exported getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `DensityAsset getFallbackAsset()`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `if(asset instanceof ExportedDensityAsset)`
- **method** `DensityAsset[] inputs()`  
  _public_
- **ctor** `isSingleInstance()`
- **method** `boolean isSkipped()`  
  _public_
- **ctor** `put(asset.exportName, exported)`
- **method** `DensityAsset secondInput()`  
  _public_
- **ctor** `setInputs(inputs)`
- **ctor** `warning("Duplicate export name for asset: " + asset.exportName)`

### class `Exported`

```java
static class Exported
```

#### Fields

- `DensityAsset asset`  
  _public_
- `Density builtInstance`  
  _public_
- `boolean singleInstance`  
  _public_

### class `Argument`

```java
static class Argument
```

#### Fields

- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`

