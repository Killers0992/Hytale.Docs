# builtin/hytalegenerator/assets/propassignments/FieldFunctionAssignmentsAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/propassignments/FieldFunctionAssignmentsAsset.java`

## Types

### class `FieldFunctionAssignmentsAsset`

```java
public class FieldFunctionAssignmentsAsset extends AssignmentsAsset /* */
```

#### Fields

- `AssignmentsAsset assignmentsAsset`  
  _private_
- `BuilderCodec<FieldFunctionAssignmentsAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `FieldFunctionAssignments.FieldDelimiter delimiter`
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `ArrayList<FieldFunctionAssignments.FieldDelimiter> delimiterList`
- `DensityAsset densityAsset`  
  _private_
- `Density functionTree`
- `String id`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_
- `Assignments propDistribution`

#### Methods / Constructors

- **ctor** `add(delimiter)`
- **ctor** `build()`
- **method** `Assignments build(@Nonnull AssignmentsAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantAssignmentsAsset()`
- **method** `new ConstantDensityAsset()`
- **ctor** `FieldDelimiter(propDistribution, asset.min, asset.max)`
- **method** `new FieldFunctionAssignments(functionTree, delimiterList, argument.runtime)`
- **ctor** `for(DelimiterAsset asset : this.delimiterAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `noPropDistribution(argument.runtime)`

### class `DelimiterAsset`

```java
static class DelimiterAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, DelimiterAsset>> /* */
```

#### Fields

- `AssignmentsAsset assignmentsAsset`  
  _private_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantAssignmentsAsset()`
- **method** `String getId()`  
  _public_

