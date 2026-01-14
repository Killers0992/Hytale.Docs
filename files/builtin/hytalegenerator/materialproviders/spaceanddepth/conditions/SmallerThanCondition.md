# builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/SmallerThanCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/SmallerThanCondition.java`

## Types

### class `SmallerThanCondition`

```java
public class SmallerThanCondition implements SpaceAndDepthMaterialProvider.Condition
```

#### Fields

- `int contextValue`
- `ConditionParameter parameter`  
  _final_
- `int threshold`  
  _final_

#### Methods / Constructors

- **method** `new MatchException(null, null)`
- **method** `boolean qualifies(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling)`  
  _public_
- **ctor** `return(contextValue < this.threshold)`
- **method** `public SmallerThanCondition(int threshold, @Nonnull ConditionParameter parameter)`
- **ctor** `switch(this.parameter)`

