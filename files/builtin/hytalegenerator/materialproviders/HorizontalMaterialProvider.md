# builtin/hytalegenerator/materialproviders/HorizontalMaterialProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/HorizontalMaterialProvider.java`

## Types

### class `HorizontalMaterialProvider`

```java
public class HorizontalMaterialProvider extends MaterialProvider<V>
```

#### Fields

- `DoubleFunctionXZ bottomY`  
  _final_
- `double bottomY`
- `MaterialProvider<V> materialProvider`  
  _final_
- `return null`
- `DoubleFunctionXZ topY`  
  _final_
- `double topY`

#### Methods / Constructors

- **ctor** `apply(context.position.x, context.position.z)`
- **ctor** `apply(context.position.x, context.position.z)`
- **method** `V getVoxelTypeAt(@Nonnull MaterialProvider.Context context)`  
  _public_
- **ctor** `getVoxelTypeAt(context)`
- **method** `public HorizontalMaterialProvider(@Nonnull MaterialProvider<V> materialProvider, @Nonnull DoubleFunctionXZ topY, @Nonnull DoubleFunctionXZ bottomY)`
- **ctor** `if(context.position.y >= topY || context.position.y < bottomY)`

