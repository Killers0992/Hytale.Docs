# server/npc/asset/builder/validators/RequiresFeatureIfValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/RequiresFeatureIfValidator.java`

## Types

### class `RequiresFeatureIfValidator`

```java
public class RequiresFeatureIfValidator extends RequiredFeatureValidator /* */
```

#### Fields

- `String attribute`  
  _final_
- `String[] description`  
  _final_
- `return false`
- `return false`
- `return null`
- `return true`
- `return true`
- `boolean value`  
  _final_

#### Methods / Constructors

- **ctor** `getDescriptionArray(feature)`
- **method** `String getErrorMessage(String context)`  
  _public_
- **method** `private RequiresFeatureIfValidator(String attribute, boolean value, @Nonnull EnumSet<Feature> feature)`
- **method** `new RequiresFeatureIfValidator(attribute, value, feature)`
- **method** `boolean staticValidate(@Nonnull FeatureEvaluatorHelper evaluatorHelper, EnumSet<Feature> requiredFeature, boolean requiredValue, boolean value)`  
  _static_
- **method** `boolean validate(FeatureEvaluatorHelper evaluatorHelper)`  
  _public_
- **method** `RequiresFeatureIfValidator withAttributes(String attribute, boolean value, @Nonnull EnumSet<Feature> feature)`  
  _static_

