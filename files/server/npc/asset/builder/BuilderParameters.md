# server/npc/asset/builder/BuilderParameters.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderParameters.java`

## Types

### class `BuilderParameters`

```java
public class BuilderParameters
```

#### Fields

- `BuilderExpressionStaticBooleanArray builderExpressionStaticBooleanArray`
- `BuilderExpressionStaticNumberArray builderExpressionStaticNumberArray`
- `BuilderExpressionStaticStringArray builderExpressionStaticStringArray`
- `String code`  
  _final_
- `String code`
- `CompileContext compileContext`  
  _protected_
- `String confine`
- `IntSet dependencies`  
  _final_
- `String description`  
  _final_
- `BuilderExpression expression`  
  _final_
- `BuilderExpression expression`
- `String fileName`  
  _final_
- `boolean hasValidate`
- `List<ExecutionContext.Instruction> instructionList`  
  _private_
- `String interfaceCode`  
  _final_
- `boolean isPrivate`  
  _final_
- `boolean isValidation`  
  _final_
- `JsonObject jsonObject`
- `String key`
- `String KEY_CONFINE`  
  _final_
- `String KEY_DESCRIPTION`  
  _final_
- `String KEY_IMPORT_STATES`  
  _final_
- `String KEY_INTERFACE`  
  _final_
- `String KEY_PARAMETERS`  
  _final_
- `String KEY_PRIVATE`  
  _final_
- `String KEY_TYPE_HINT`  
  _final_
- `String KEY_VALIDATE`  
  _final_
- `String KEY_VALUE`  
  _final_
- `Schema> map`
- `JsonObject modify`
- `Parameter p`
- `Parameter> parameters`
- `JsonElement parameterValue`
- `ObjectSchema props`
- `return props`
- `ObjectSchema schema`
- `return schema`
- `StdScope scope`  
  _protected_
- `String type`
- `String validate`

#### Methods / Constructors

- **ctor** `add(d)`
- **method** `void addDependency(int d)`  
  _public_
- **method** `void addParametersToScope()`  
  _public_
- **method** `protected BuilderParameters(StdScope scope, String fileName, String interfaceCode)`
- **method** `protected BuilderParameters(StdScope scope, String fileName, String interfaceCode, IntSet dependencies)`
- **method** `protected BuilderParameters(@Nonnull BuilderParameters other)`
- **method** `ValueType compile(@Nonnull String expression)`  
  _public_
- **method** `new CompileContext()`
- **ctor** `copyOf(this.scope)`
- **method** `void createCompileContext()`  
  _public_
- **method** `StdScope createScope()`  
  _public_
- **method** `void disposeCompileContext()`  
  _public_
- **ctor** `expectObject(parameterValue, "Parameters")`
- **ctor** `expectObject(element)`
- **method** `Parameter fromJSON(@Nonnull JsonElement element, @Nonnull BuilderParameters builderParameters, String parameterName)`  
  _static_
- **ctor** `get(name)`
- **ctor** `get("Parameters")`
- **ctor** `getAsOperand()`
- **method** `CompileContext getCompileContext()`  
  _public_
- **method** `ExecutionContext.Operand getConstantOperand()`  
  _public_
- **method** `IntSet getDependencies()`  
  _public_
- **method** `String getDescription()`  
  _public_
- **method** `BuilderExpression getExpression()`  
  _public_
- **method** `String getFileName()`  
  _public_
- **method** `List<ExecutionContext.Instruction> getInstructions()`  
  _public_
- **ctor** `getInstructions()`
- **method** `String getInterfaceCode()`  
  _public_
- **ctor** `getKey()`
- **method** `ValueType getParameterType(String name)`  
  _public_
- **method** `StdScope getScope()`  
  _public_
- **ctor** `getType()`
- **ctor** `if(expression instanceof com.hypixel.hytale.server.npc.asset.builder.expression.BuilderExpressionStaticEmptyArray)`
- **ctor** `if(hasValidate && confine != null)`
- **method** `new IllegalStateException("Duplicate entry '" + key + "' in 'Parameters' block")`
- **method** `new IllegalStateException("Parameter '" + key + "' in 'Parameters' block hides parameter from parent scope")`
- **method** `new IllegalStateException("TypeHint missing for parameter " + parameterName)`
- **method** `new IllegalStateException("TypeHint must be one of STRING, NUMBER, BOOLEAN for parameter " + parameterName)`
- **method** `new IllegalStateException("Only either 'Confine' or 'Validate' allowed for parameter " + parameterName)`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `boolean isPrivate()`  
  _public_
- **method** `boolean isValidation()`  
  _public_
- **method** `new ObjectSchema()`
- **method** `new ObjectSchema()`
- **method** `public Parameter(BuilderExpression expression, String description, String code, boolean isValidation, boolean isPrivate)`
- **method** `void readJSON(@Nonnull JsonObject jsonObject, @Nonnull StateMappingHelper stateHelper)`  
  _public_
- **ctor** `readString(jsonObject, "TypeHint")`
- **ctor** `readString(jsonObject, "Validate", null)`
- **ctor** `readString(jsonObject, "Confine", null)`
- **ctor** `setProperties(map)`
- **ctor** `setTitle("Parameters")`
- **ctor** `setTitle("Parameter")`
- **ctor** `this(other.scope, other.fileName, other.interfaceCode, other.dependencies)`
- **method** `ObjectSchema toSchema(@Nonnull SchemaContext context)`  
  _static_
- **method** `ObjectSchema toSchema(@Nonnull SchemaContext context)`  
  _static_
- **method** `void validateNoDuplicateParameters(@Nonnull BuilderParameters other)`  
  _public_

### class `Parameter`

```java
static class Parameter
```

#### Fields

- `BuilderExpressionStaticBooleanArray builderExpressionStaticBooleanArray`
- `BuilderExpressionStaticNumberArray builderExpressionStaticNumberArray`
- `BuilderExpressionStaticStringArray builderExpressionStaticStringArray`
- `String code`  
  _final_
- `String code`
- `String confine`
- `String description`  
  _final_
- `BuilderExpression expression`  
  _final_
- `BuilderExpression expression`
- `boolean hasValidate`
- `List<ExecutionContext.Instruction> instructionList`  
  _private_
- `boolean isPrivate`  
  _final_
- `boolean isValidation`  
  _final_
- `JsonObject jsonObject`
- `String KEY_CONFINE`  
  _final_
- `String KEY_DESCRIPTION`  
  _final_
- `String KEY_PRIVATE`  
  _final_
- `String KEY_TYPE_HINT`  
  _final_
- `String KEY_VALIDATE`  
  _final_
- `String KEY_VALUE`  
  _final_
- `Schema> map`
- `ObjectSchema props`
- `return props`
- `String type`
- `String validate`

#### Methods / Constructors

- **ctor** `expectObject(element)`
- **method** `Parameter fromJSON(@Nonnull JsonElement element, @Nonnull BuilderParameters builderParameters, String parameterName)`  
  _static_
- **method** `String getDescription()`  
  _public_
- **method** `BuilderExpression getExpression()`  
  _public_
- **ctor** `if(expression instanceof com.hypixel.hytale.server.npc.asset.builder.expression.BuilderExpressionStaticEmptyArray)`
- **ctor** `if(hasValidate && confine != null)`
- **method** `new IllegalStateException("TypeHint missing for parameter " + parameterName)`
- **method** `new IllegalStateException("TypeHint must be one of STRING, NUMBER, BOOLEAN for parameter " + parameterName)`
- **method** `new IllegalStateException("Only either 'Confine' or 'Validate' allowed for parameter " + parameterName)`
- **method** `boolean isPrivate()`  
  _public_
- **method** `boolean isValidation()`  
  _public_
- **method** `new ObjectSchema()`
- **method** `public Parameter(BuilderExpression expression, String description, String code, boolean isValidation, boolean isPrivate)`
- **ctor** `readString(jsonObject, "TypeHint")`
- **ctor** `readString(jsonObject, "Validate", null)`
- **ctor** `readString(jsonObject, "Confine", null)`
- **ctor** `setProperties(map)`
- **ctor** `setTitle("Parameter")`
- **method** `ObjectSchema toSchema(@Nonnull SchemaContext context)`  
  _static_

