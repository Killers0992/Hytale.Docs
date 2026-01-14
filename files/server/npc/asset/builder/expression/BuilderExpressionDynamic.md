# server/npc/asset/builder/expression/BuilderExpressionDynamic.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionDynamic.java`

## Types

### class `BuilderExpressionDynamic`

```java
abstract class BuilderExpressionDynamic extends BuilderExpression /* */
```

#### Fields

- `JsonElement computeValue`
- `String expression`  
  _final_
- `String expression`
- `return false`
- `ExecutionContext.Instruction[] instructionSequence`  
  _final_
- `ExecutionContext.Instruction[] instructionSequence`
- `JsonObject jsonObject`
- `String KEY_COMPUTE`  
  _final_
- `ExecutionContext.Operand operand`
- `ObjectSchema s`
- `ValueType type`

#### Methods / Constructors

- **method** `public BuilderExpressionDynamic(String expression, ExecutionContext.Instruction[] instructionSequence)`
- **ctor** `compile(expression)`
- **method** `Schema computableSchema(Schema toWrap)`  
  _static_
- **method** `void execute(@Nonnull ExecutionContext executionContext)`  
  _protected_
- **ctor** `expectStringElement(computeValue, "Compute")`
- **method** `BuilderExpression fromJSON(@Nonnull JsonElement jsonElement, @Nonnull BuilderParameters builderParameters)`  
  _static_
- **ctor** `fromOperand(operand)`
- **ctor** `get("Compute")`
- **ctor** `getAsJsonObject()`
- **ctor** `getConstantOperand()`
- **method** `String getExpression()`  
  _public_
- **ctor** `if(computeValue == null)`
- **ctor** `if(operand != null)`
- **method** `boolean isStatic()`  
  _public_
- **method** `new ObjectSchema()`
- **ctor** `requireNonNull(executionContext, "ExecutionContext not initialised")`
- **ctor** `setAdditionalProperties(false)`
- **ctor** `setRequired(new String[] { "Compute" })`
- **ctor** `setTitle("ExpressionDynamic")`
- **ctor** `switch(type)`
- **ctor** `toArray(x$0 -> new ExecutionContext.Instruction[x$0])`
- **method** `Schema toSchema()`  
  _static_

