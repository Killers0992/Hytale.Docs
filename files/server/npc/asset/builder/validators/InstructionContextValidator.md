# server/npc/asset/builder/validators/InstructionContextValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/InstructionContextValidator.java`

## Types

### class `InstructionContextValidator`

```java
public class InstructionContextValidator extends Validator /* */
```

#### Fields

- `EnumSet<ComponentContext> componentContexts`  
  _final_
- `EnumSet<InstructionType> instructionTypes`  
  _final_
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append(" not valid")`
- **ctor** `append(breadcrumbs)`
- **method** `String getErrorMessage(@Nonnull String value, @Nonnull InstructionType instructionContext, boolean instructionMatched, @Nonnull ComponentContext componentContext, boolean extraMatched, String breadcrumbs)`  
  _static_
- **method** `InstructionContextValidator inInstructions(EnumSet<InstructionType> instructionTypes, EnumSet<ComponentContext> componentContexts)`  
  _static_
- **method** `private InstructionContextValidator(EnumSet<InstructionType> instructionTypes, EnumSet<ComponentContext> componentContexts)`
- **method** `new InstructionContextValidator(instructionTypes, componentContexts)`
- **ctor** `toString()`

