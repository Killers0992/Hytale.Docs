# builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/OrCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/OrCondition.java`

## Types

### class `OrCondition`

```java
public class OrCondition implements SpaceAndDepthMaterialProvider.Condition
```

#### Fields

- `SpaceAndDepthMaterialProvider.Condition[] conditions`  
  _final_
- `return false`
- `int i`
- `return true`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < conditions.size()`
- **ctor** `for(SpaceAndDepthMaterialProvider.Condition c : this.conditions)`
- **ctor** `get(i)`
- **ctor** `if(this.conditions[i] == null)`
- **method** `new IllegalArgumentException("conditions contains null element")`
- **method** `public OrCondition(@Nonnull List<SpaceAndDepthMaterialProvider.Condition> conditions)`
- **method** `boolean qualifies(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling)`  
  _public_

