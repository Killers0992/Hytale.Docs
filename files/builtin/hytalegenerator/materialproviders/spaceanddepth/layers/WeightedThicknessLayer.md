# builtin/hytalegenerator/materialproviders/spaceanddepth/layers/WeightedThicknessLayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/layers/WeightedThicknessLayer.java`

## Types

### class `WeightedThicknessLayer`

```java
public class WeightedThicknessLayer extends SpaceAndDepthMaterialProvider.Layer<V> /* */
```

#### Fields

- `MaterialProvider<V> materialProvider`  
  _final_
- `FastRandom random`
- `SeedGenerator seedGenerator`  
  _final_
- `WeightedMap<Integer> thicknessPool`  
  _final_

#### Methods / Constructors

- **method** `MaterialProvider<V> getMaterialProvider()`  
  _public_
- **method** `int getThicknessAt(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling, double distanceTOBiomeEdge)`  
  _public_
- **ctor** `intValue()`
- **method** `public WeightedThicknessLayer(@Nonnull WeightedMap<Integer> thicknessPool, @Nullable MaterialProvider<V> materialProvider, @Nonnull SeedBox seedBox)`

