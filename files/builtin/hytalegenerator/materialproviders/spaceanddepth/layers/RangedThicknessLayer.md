# builtin/hytalegenerator/materialproviders/spaceanddepth/layers/RangedThicknessLayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/layers/RangedThicknessLayer.java`

## Types

### class `RangedThicknessLayer`

```java
public class RangedThicknessLayer extends SpaceAndDepthMaterialProvider.Layer<V> /* */
```

#### Fields

- `int delta`  
  _final_
- `MaterialProvider<V> materialProvider`  
  _final_
- `int max`  
  _final_
- `int min`  
  _final_
- `FastRandom random`
- `SeedGenerator seedGenerator`  
  _final_

#### Methods / Constructors

- **method** `MaterialProvider<V> getMaterialProvider()`  
  _public_
- **method** `int getThicknessAt(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling, double distanceTOBiomeEdge)`  
  _public_
- **ctor** `if(this.delta < 0)`
- **method** `new IllegalArgumentException("min greater than max")`
- **method** `public RangedThicknessLayer(int minInclusive, int maxInclusive, @Nonnull SeedBox seedBox, @Nullable MaterialProvider<V> materialProvider)`

