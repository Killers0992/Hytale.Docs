# builtin/hytalegenerator/assets/materialproviders/spaceanddepth/conditionassets/OrConditionAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/spaceanddepth/conditionassets/OrConditionAsset.java`

## Types

### class `OrConditionAsset`

```java
public class OrConditionAsset extends ConditionAsset /* */
```

#### Fields

- `BuilderCodec<OrConditionAsset> CODEC`  
  _final_
- `ConditionAsset[] conditionAssets`  
  _private_
- `ArrayList<SpaceAndDepthMaterialProvider.Condition> conditions`

#### Methods / Constructors

- **ctor** `build()`
- **method** `SpaceAndDepthMaterialProvider.Condition build()`  
  _public_
- **ctor** `for(ConditionAsset asset : this.conditionAssets)`
- **ctor** `if(asset == null)`
- **method** `new OrCondition(conditions)`
- **ctor** `warning("Null condition asset found, skipped.")`

