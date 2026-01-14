# server/npc/asset/builder/validators/RequiresOneOfFeaturesValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/RequiresOneOfFeaturesValidator.java`

## Types

### class `RequiresOneOfFeaturesValidator`

```java
public class RequiresOneOfFeaturesValidator extends RequiredFeatureValidator /* */
```

#### Fields

- `String[] description`  
  _final_
- `return false`
- `EnumSet<Feature> requiredFeature`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `getDescriptionArray(requiredFeature)`
- **method** `String getErrorMessage(String context)`  
  _public_
- **method** `private RequiresOneOfFeaturesValidator(@Nonnull EnumSet<Feature> requiredFeature)`
- **method** `new RequiresOneOfFeaturesValidator(requiredFeature)`
- **method** `boolean validate(@Nonnull FeatureEvaluatorHelper evaluatorHelper)`  
  _public_
- **method** `RequiresOneOfFeaturesValidator withFeatures(@Nonnull EnumSet<Feature> requiredFeature)`  
  _static_

