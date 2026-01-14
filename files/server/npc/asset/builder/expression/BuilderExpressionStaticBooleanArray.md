# server/npc/asset/builder/expression/BuilderExpressionStaticBooleanArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionStaticBooleanArray.java`

## Types

### class `BuilderExpressionStaticBooleanArray`

```java
public class BuilderExpressionStaticBooleanArray extends BuilderExpression /* */
```

#### Fields

- `boolean[] array`
- `boolean[] booleanArray`  
  _final_
- `JsonElement element`
- `int i`
- `BuilderExpressionStaticBooleanArray INSTANCE_EMPTY`  
  _final_
- `return null`
- `return null`
- `JsonPrimitive primitive`
- `int size`
- `< size`
- `return true`

#### Methods / Constructors

- **method** `void addToScope(String name, @Nonnull StdScope scope)`  
  _public_
- **ctor** `addVar(name, this.booleanArray)`
- **method** `new BuilderExpressionStaticBooleanArray(ArrayUtil.EMPTY_BOOLEAN_ARRAY)`
- **method** `public BuilderExpressionStaticBooleanArray(boolean[] array)`
- **method** `new BuilderExpressionStaticBooleanArray(array)`
- **ctor** `changeValue(name, this.booleanArray)`
- **ctor** `for(int i = 0; i < size; i++)`
- **method** `BuilderExpressionStaticBooleanArray fromJSON(@Nonnull JsonArray jsonArray)`  
  _static_
- **ctor** `get(i)`
- **ctor** `getAsBoolean()`
- **ctor** `getAsJsonPrimitive()`
- **method** `boolean[] getBooleanArray(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _public_
- **method** `boolean isStatic()`  
  _public_
- **ctor** `size()`
- **method** `void updateScope(@Nonnull StdScope scope, String name, ExecutionContext executionContext)`  
  _public_

