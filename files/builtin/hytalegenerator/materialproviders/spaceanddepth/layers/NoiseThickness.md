# builtin/hytalegenerator/materialproviders/spaceanddepth/layers/NoiseThickness.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/layers/NoiseThickness.java`

## Types

### class `NoiseThickness`

```java
public class NoiseThickness extends SpaceAndDepthMaterialProvider.Layer<V> /* */
```

#### Fields

- `Density.Context childContext`
- `Density density`  
  _final_
- `MaterialProvider<V> materialProvider`  
  _final_

#### Methods / Constructors

- **ctor** `Context()`
- **method** `MaterialProvider<V> getMaterialProvider()`  
  _public_
- **method** `int getThicknessAt(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling, double distanceToBiomeEdge)`  
  _public_
- **method** `public NoiseThickness(@Nonnull Density density, @Nullable MaterialProvider<V> materialProvider)`
- **ctor** `process(childContext)`
- **method** `new Vector3d(x, y, z)`

