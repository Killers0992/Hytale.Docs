# builtin/hytalegenerator/assets/propassignments/SandwichAssignmentsAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/propassignments/SandwichAssignmentsAsset.java`

## Types

### class `SandwichAssignmentsAsset`

```java
public class SandwichAssignmentsAsset extends AssignmentsAsset /* */
```

#### Fields

- `AssignmentsAsset assignmentsAsset`  
  _private_
- `BuilderCodec<SandwichAssignmentsAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `SandwichAssignments.VerticalDelimiter delimiter`
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `ArrayList<SandwichAssignments.VerticalDelimiter> delimiterList`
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
- **ctor** `for(DelimiterAsset asset : this.delimiterAssets)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `noPropDistribution(argument.runtime)`
- **method** `new SandwichAssignments(delimiterList, argument.runtime)`
- **ctor** `VerticalDelimiter(propDistribution, asset.min, asset.max)`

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

