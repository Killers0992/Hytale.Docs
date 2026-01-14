# builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/EqualsCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/spaceanddepth/conditions/EqualsCondition.java`

## Types

### class `EqualsCondition`

```java
public class EqualsCondition implements SpaceAndDepthMaterialProvider.Condition
```

#### Fields

- `int contextValue`
- `ConditionParameter parameter`  
  _final_
- `int value`  
  _final_

#### Methods / Constructors

- **method** `public EqualsCondition(int value, @Nonnull ConditionParameter parameter)`
- **method** `new MatchException(null, null)`
- **method** `boolean qualifies(int x, int y, int z, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling)`  
  _public_
- **ctor** `return(contextValue == this.value)`
- **ctor** `switch(this.parameter)`

