# server/npc/asset/builder/InstructionContextHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/InstructionContextHelper.java`

## Types

### class `InstructionContextHelper`

```java
public class InstructionContextHelper
```

#### Fields

- `ComponentContext componentContext`  
  _private_
- `ComponentContext>> componentContextEvaluators`
- `InstructionType context`  
  _final_

#### Methods / Constructors

- **ctor** `accept(instructionContext, componentContext)`
- **ctor** `add(evaluator)`
- **method** `void addComponentContextEvaluator(BiConsumer<InstructionType, ComponentContext> evaluator)`  
  _public_
- **ctor** `contains(this.context)`
- **ctor** `contains(instructionContext)`
- **method** `boolean extraContextMatches(@Nullable EnumSet<ComponentContext> contexts)`  
  _public_
- **method** `boolean extraContextMatches(@Nullable EnumSet<ComponentContext> validContexts, ComponentContext context)`  
  _static_
- **ctor** `for(BiConsumer<InstructionType, ComponentContext> evaluator : this.componentContextEvaluators)`
- **method** `ComponentContext getComponentContext()`  
  _public_
- **method** `InstructionType getInstructionContext()`  
  _public_
- **method** `new IllegalStateException("Calling validateComponentContext on a InstructionContextHelper that is not part of a component!")`
- **method** `public InstructionContextHelper(InstructionType context)`
- **method** `boolean isComponent()`  
  _public_
- **method** `boolean isInCorrectInstruction(@Nonnull EnumSet<InstructionType> validTypes)`  
  _public_
- **method** `boolean isInCorrectInstruction(@Nonnull EnumSet<InstructionType> validTypes, InstructionType instructionContext)`  
  _static_
- **method** `new ObjectArrayList()`
- **ctor** `return(this.context == InstructionType.Component)`
- **method** `void setComponentContext(ComponentContext context)`  
  _public_
- **method** `void validateComponentContext(InstructionType instructionContext, ComponentContext componentContext)`  
  _public_

