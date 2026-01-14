# builtin/hytalegenerator/assets/propstageiterations/PropRuntimeAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/propstageiterations/PropRuntimeAsset.java`

## Types

### class `PropRuntimeAsset`

```java
public class PropRuntimeAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, PropRuntimeAsset>> /* */
```

#### Fields

- `AssignmentsAsset assignmentsAsset`  
  _private_
- `PropRuntimeAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `PositionProviderAsset positionProviderAsset`  
  _private_
- `int runtime`  
  _private_
- `boolean skip`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `PositionProvider buildPositionProvider(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`  
  _public_
- **method** `Assignments buildPropDistribution(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, int runtime, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantAssignmentsAsset()`
- **method** `String getId()`  
  _public_
- **method** `int getRuntime()`  
  _public_
- **method** `boolean isSkip()`  
  _public_
- **method** `new ListPositionProviderAsset()`

