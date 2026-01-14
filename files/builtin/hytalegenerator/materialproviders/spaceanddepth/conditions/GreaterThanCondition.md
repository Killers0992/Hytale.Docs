# builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/GreaterThanCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/GreaterThanCondition.java`

## Types

### class `GreaterThanCondition`

```java
public class GreaterThanCondition implements SpaceAndDepthMaterialProvider.Condition
```

#### Fields

- `int contextValue`
- `ConditionParameter parameter`  
  _final_
- `int threshold`  
  _final_

#### Methods / Constructors

- **method** `public GreaterThanCondition(int threshold, @Nonnull ConditionParameter parameter)`
- **method** `new MatchException(null, null)`
- **method** `boolean qualifies(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling)`  
  _public_
- **ctor** `return(contextValue > this.threshold)`
- **ctor** `switch(this.parameter)`

