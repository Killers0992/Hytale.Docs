# server/npc/asset/builder/BuilderParameters$Parameter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderParameters$Parameter.java`

## Types

### class `Parameter`

```java
public class Parameter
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

