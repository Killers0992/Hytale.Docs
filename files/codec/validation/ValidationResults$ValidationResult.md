# codec/validation/ValidationResults$ValidationResult.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/validation/ValidationResults$ValidationResult.java`

## Types

### class `ValidationResult`

```java
final class ValidationResult extends Record /* */
```

#### Fields

- `String reason`  
  _final_
- `ValidationResults.Result result`  
  _final_

#### Methods / Constructors

- **ctor** `append("\n")`
- **method** `boolean appendResult(@Nonnull StringBuilder sb)`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `ValidationResult fail(String reason)`  
  _static_
- **method** `int hashCode()`  
  _final_
- **method** `String reason()`  
  _public_
- **method** `ValidationResults.Result result()`  
  _public_
- **ctor** `return(this.result == ValidationResults.Result.FAIL)`
- **method** `String toString()`  
  _final_
- **method** `public ValidationResult(ValidationResults.Result result, String reason)`
- **method** `new ValidationResult(ValidationResults.Result.FAIL, reason)`
- **method** `new ValidationResult(ValidationResults.Result.WARNING, reason)`
- **method** `ValidationResult warn(String reason)`  
  _static_

