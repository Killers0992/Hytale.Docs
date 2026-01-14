# builtin/hytalegenerator/assets/materialproviders/spaceanddepth/conditionassets/AndConditionAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/spaceanddepth/conditionassets/AndConditionAsset.java`

## Types

### class `AndConditionAsset`

```java
public class AndConditionAsset extends ConditionAsset /* */
```

#### Fields

- `BuilderCodec<AndConditionAsset> CODEC`  
  _final_
- `ConditionAsset[] conditionAssets`  
  _private_
- `ArrayList<SpaceAndDepthMaterialProvider.Condition> conditions`

#### Methods / Constructors

- **method** `new AndCondition(conditions)`
- **ctor** `build()`
- **method** `SpaceAndDepthMaterialProvider.Condition build()`  
  _public_
- **ctor** `for(ConditionAsset asset : this.conditionAssets)`
- **ctor** `if(asset == null)`
- **ctor** `warning("Null condition asset found, skipped.")`

