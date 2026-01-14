# server/npc/asset/builder/validators/BooleanImplicationValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/BooleanImplicationValidator.java`

## Types

### class `BooleanImplicationValidator`

```java
public class BooleanImplicationValidator extends Validator /* */
```

#### Fields

- `boolean antecedent`
- `String[] antecedentSet`  
  _final_
- `boolean antecedentState`  
  _final_
- `boolean anyAntecedent`  
  _final_
- `String[] consequentSet`  
  _final_
- `boolean consequentState`  
  _final_
- `return false`
- `return false`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `allMatch(antecedents, this.antecedentState)`
- **method** `boolean allMatch(@Nonnull boolean[] values, boolean expected)`  
  _private_
- **method** `boolean anyMatch(@Nonnull boolean[] values, boolean expected)`  
  _private_
- **method** `private BooleanImplicationValidator(String[] antecedentSet, boolean antecedentState, String[] consequentSet, boolean consequentState, boolean anyAntecedent)`
- **method** `new BooleanImplicationValidator(antecedentSet, antecedentState, consequentSet, consequentState, anyAntecedent)`
- **method** `String errorMessage()`  
  _public_
- **ctor** `for(boolean value : values)`
- **ctor** `for(boolean value : values)`
- **method** `boolean test(@Nonnull boolean[] antecedents, @Nonnull boolean[] consequents)`  
  _public_
- **method** `BooleanImplicationValidator withAttributes(String[] antecedentSet, boolean antecedentState, String[] consequentSet, boolean consequentState, boolean anyAntecedent)`  
  _static_

