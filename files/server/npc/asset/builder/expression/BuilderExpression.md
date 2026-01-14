# server/npc/asset/builder/expression/BuilderExpression.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpression.java`

## Types

### class `BuilderExpression`

```java
abstract class BuilderExpression
```

#### Fields

- `BuilderExpression builderExpression`
- `return builderExpression`
- `BuilderExpression builderExpression`
- `return builderExpression`
- `JsonElement firstElement`
- `SchemaGenerator INSTANCE`  
  _static_
- `JsonArray jsonArray`
- `BuilderExpression jsonPrimitive`
- `return jsonPrimitive`
- `JsonPrimitive jsonPrimitive`
- `JsonPrimitive jsonPrimitive`
- `return null`
- `BuilderExpression result`
- `return result`
- `BuilderExpression result`
- `return result`
- `Schema s`
- `return s`
- `String STATIC`  
  _final_

#### Methods / Constructors

- **method** `void addToScope(String name, StdScope scope)`  
  _public_
- **method** `void compile(BuilderParameters builderParameters)`  
  _public_
- **method** `BuilderExpression fromJSON(@Nonnull JsonElement jsonElement, @Nonnull BuilderParameters builderParameters, boolean constantsOnly)`  
  _static_
- **ctor** `fromJSON(jsonElement, builderParameters)`
- **method** `BuilderExpression fromJSON(@Nonnull JsonElement jsonElement, @Nonnull BuilderParameters builderParameters, ValueType expectedType)`  
  _static_
- **ctor** `fromJSON(jsonElement, builderParameters)`
- **method** `BuilderExpression fromJSON(@Nonnull JsonElement jsonElement, @Nonnull BuilderParameters builderParameters)`  
  _static_
- **ctor** `fromJSON(jsonElement, builderParameters)`
- **ctor** `fromJSON(jsonArray)`
- **ctor** `fromJSON(jsonArray)`
- **ctor** `fromJSON(jsonArray)`
- **method** `BuilderExpression fromOperand(@Nonnull ExecutionContext.Operand operand)`  
  _static_
- **ctor** `get(0)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonPrimitive()`
- **ctor** `getAsJsonPrimitive()`
- **method** `boolean getBoolean(ExecutionContext executionContext)`  
  _public_
- **method** `boolean[] getBooleanArray(ExecutionContext executionContext)`  
  _public_
- **method** `String getExpression()`  
  _public_
- **method** `int[] getIntegerArray(ExecutionContext executionContext)`  
  _public_
- **method** `double getNumber(ExecutionContext executionContext)`  
  _public_
- **method** `double[] getNumberArray(ExecutionContext executionContext)`  
  _public_
- **method** `String getSchemaName()`  
  _public_
- **method** `String getString(ExecutionContext executionContext)`  
  _public_
- **method** `String[] getStringArray(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _abstract_
- **method** `new IllegalStateException("BuilderExpression: Reading number is not supported")`
- **method** `new IllegalStateException("BuilderExpression: Reading string is not supported")`
- **method** `new IllegalStateException("BuilderExpression: Reading boolean is not supported")`
- **method** `new IllegalStateException("BuilderExpression: Reading number array is not supported")`
- **method** `new IllegalStateException("BuilderExpression: Reading integer is not supported")`
- **method** `new IllegalStateException("BuilderExpression: Reading string array is not supported")`
- **method** `new IllegalStateException("BuilderExpression: Reading boolean array is not supported")`
- **method** `new IllegalStateException("This type of builder expression cannot be added to a scope")`
- **method** `new IllegalStateException("This type of builder expression cannot update a scope")`
- **method** `new IllegalStateException("Operand cannot be converted to builder expression")`
- **method** `boolean isStatic()`  
  _abstract_
- **ctor** `readJSONPrimitive(jsonElement)`
- **method** `BuilderExpression readJSONPrimitive(@Nonnull JsonElement jsonElement)`  
  _static_
- **ctor** `readStaticArray(jsonElement)`
- **method** `BuilderExpression readStaticArray(@Nonnull JsonElement jsonElement)`  
  _static_
- **ctor** `refDefinition(SchemaGenerator.INSTANCE)`
- **method** `new Schema()`
- **method** `new SchemaGenerator()`
- **ctor** `setTitle("Expression")`
- **ctor** `switch(operand.type)`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _static_
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **method** `void updateScope(StdScope scope, String name, ExecutionContext executionContext)`  
  _public_

### class `SchemaGenerator`

```java
static class SchemaGenerator implements SchemaConvertable<Void>, NamedSchema
```

#### Fields

- `SchemaGenerator INSTANCE`  
  _static_
- `Schema s`
- `return s`

#### Methods / Constructors

- **method** `String getSchemaName()`  
  _public_
- **method** `new Schema()`
- **method** `new SchemaGenerator()`
- **ctor** `setTitle("Expression")`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

