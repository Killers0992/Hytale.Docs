# builtin/hytalegenerator/materialproviders/spaceanddepth/layers/ConstantThicknessLayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/layers/ConstantThicknessLayer.java`

## Types

### class `ConstantThicknessLayer`

```java
public class ConstantThicknessLayer extends SpaceAndDepthMaterialProvider.Layer<V>
```

#### Fields

- `MaterialProvider<V> materialProvider`  
  _final_
- `int thickness`  
  _final_

#### Methods / Constructors

- **method** `public ConstantThicknessLayer(int thickness, @Nullable MaterialProvider<V> materialProvider)`
- **method** `MaterialProvider<V> getMaterialProvider()`  
  _public_
- **method** `int getThicknessAt(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling, double distanceTOBiomeEdge)`  
  _public_

