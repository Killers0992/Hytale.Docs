# server/npc/asset/builder/validators/RequiresFeatureIfEnumValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/RequiresFeatureIfEnumValidator.java`

## Types

### class `RequiresFeatureIfEnumValidator`

```java
public class RequiresFeatureIfEnumValidator extends Enum<E> & Supplier<String>> /* */ extends RequiredFeatureValidator /* */
```

#### Fields

- `String attribute`  
  _final_
- `String[] description`  
  _final_
- `return false`
- `return false`
- `return null`
- `value TE`
- `return true`
- `return true`
- `E value`  
  _final_

#### Methods / Constructors

- **ctor** `getDescriptionArray(feature)`
- **method** `String getErrorMessage(String context)`  
  _public_
- **method** `private RequiresFeatureIfEnumValidator(String attribute, E value, @Nonnull EnumSet<Feature> feature)`
- **method** `boolean staticValidate(@Nonnull FeatureEvaluatorHelper evaluatorHelper, EnumSet<Feature> requiredFeature, E requiredValue, E value)`
- **method** `boolean validate(FeatureEvaluatorHelper evaluatorHelper)`  
  _public_
- **method** `RequiresFeatureIfEnumValidator withAttributes(String attribute, E value, @Nonnull EnumSet<Feature> feature)`

