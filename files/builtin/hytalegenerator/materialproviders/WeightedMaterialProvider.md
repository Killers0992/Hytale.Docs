# builtin/hytalegenerator/materialproviders/WeightedMaterialProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/WeightedMaterialProvider.java`

## Types

### class `WeightedMaterialProvider`

```java
public class WeightedMaterialProvider extends MaterialProvider<V> /* */
```

#### Fields

- `double noneProbability`  
  _final_
- `return null`
- `MaterialProvider<V> pick`
- `FastRandom random`
- `long seed`
- `SeedGenerator seedGenerator`  
  _final_
- `WeightedMap<MaterialProvider<V>> weightedMap`  
  _final_

#### Methods / Constructors

- **method** `new FastRandom(seed)`
- **method** `V getVoxelTypeAt(@Nonnull MaterialProvider.Context context)`  
  _public_
- **ctor** `getVoxelTypeAt(context)`
- **ctor** `seedAt(context.position.x, context.position.y, context.position.z)`
- **method** `public WeightedMaterialProvider(@Nonnull WeightedMap<MaterialProvider<V>> weightedMap, @Nonnull SeedBox seedBox, double noneProbability)`

