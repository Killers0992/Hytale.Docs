# codec/validation/ThrowingValidationResults.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/validation/ThrowingValidationResults.java`

## Types

### class `ThrowingValidationResults`

```java
public class ThrowingValidationResults extends ValidationResults
```

#### Fields

- `boolean failed`
- `StringBuilder sb`

#### Methods / Constructors

- **method** `void add(@Nonnull ValidationResults.ValidationResult result)`  
  _public_
- **ctor** `append("\n")`
- **ctor** `append("Results:\n")`
- **ctor** `appendDetailsTo(sb)`
- **ctor** `appendResult(sb)`
- **method** `new StringBuilder("Failed to validate asset!\n")`
- **ctor** `super(extraInfo)`
- **method** `public ThrowingValidationResults(ExtraInfo extraInfo)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

