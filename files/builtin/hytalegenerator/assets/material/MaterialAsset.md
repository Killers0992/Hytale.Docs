# builtin/hytalegenerator/assets/material/MaterialAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/material/MaterialAsset.java`

## Types

### class `MaterialAsset`

```java
public class MaterialAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, MaterialAsset>>, Cleanable /* */
```

#### Fields

- `MaterialAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `FluidMaterial fluid`
- `String fluidName`  
  _private_
- `String id`  
  _private_
- `SolidMaterial solid`
- `String solidName`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Material build(@Nonnull MaterialCache materialCache)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `getFluidMaterial(this.fluidName)`
- **method** `String getId()`  
  _public_
- **ctor** `getSolidMaterial(this.solidName)`
- **method** `new Material(solid, fluid)`
- **method** `public MaterialAsset(@Nonnull String solidName, @Nonnull String fluidName)`
- **method** `public MaterialAsset()`

