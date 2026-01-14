# builtin/hytalegenerator/assets/propassignments/WeightedAssignmentsAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/propassignments/WeightedAssignmentsAsset.java`

## Types

### class `WeightedAssignmentsAsset`

```java
public class WeightedAssignmentsAsset extends AssignmentsAsset /* */
```

#### Fields

- `AssignmentsAsset assignmentsAsset`  
  _private_
- `SeedBox childSeed`
- `BuilderCodec<WeightedAssignmentsAsset> CODEC`  
  _final_
- `WeightedAssets> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `String seed`  
  _private_
- `double skipChance`  
  _private_
- `double weight`  
  _private_
- `WeightedAssets[] weightedAssets`  
  _private_
- `WeightedMap<Assignments> weightMap`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Assignments build(@Nonnull AssignmentsAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `child(this.seed)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantAssignmentsAsset()`
- **ctor** `for(WeightedAssets asset : this.weightedAssets)`
- **ctor** `for(WeightedAssets weightedAsset : this.weightedAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `noPropDistribution(argument.runtime)`
- **method** `new WeightedMap()`

### class `WeightedAssets`

```java
static class WeightedAssets implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, WeightedAssets>> /* */
```

#### Fields

- `AssignmentsAsset assignmentsAsset`  
  _private_
- `WeightedAssets> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `double weight`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantAssignmentsAsset()`
- **method** `String getId()`  
  _public_

