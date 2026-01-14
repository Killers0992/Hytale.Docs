# server/npc/asset/builder/expression/BuilderExpressionStaticStringArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionStaticStringArray.java`

## Types

### class `BuilderExpressionStaticStringArray`

```java
public class BuilderExpressionStaticStringArray extends BuilderExpression /* */
```

#### Fields

- `String[] array`
- `JsonElement element`
- `int i`
- `BuilderExpressionStaticStringArray INSTANCE_EMPTY`  
  _final_
- `return null`
- `return null`
- `JsonPrimitive primitive`
- `int size`
- `< size`
- `String[] stringArray`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void addToScope(String name, @Nonnull StdScope scope)`  
  _public_
- **ctor** `addVar(name, this.stringArray)`
- **method** `new BuilderExpressionStaticStringArray(ArrayUtil.EMPTY_STRING_ARRAY)`
- **method** `public BuilderExpressionStaticStringArray(String[] array)`
- **method** `new BuilderExpressionStaticStringArray(array)`
- **ctor** `changeValue(name, this.stringArray)`
- **ctor** `for(int i = 0; i < size; i++)`
- **method** `BuilderExpressionStaticStringArray fromJSON(@Nonnull JsonArray jsonArray)`  
  _static_
- **ctor** `get(i)`
- **ctor** `getAsJsonPrimitive()`
- **ctor** `getAsString()`
- **method** `String[] getStringArray(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _public_
- **method** `boolean isStatic()`  
  _public_
- **ctor** `size()`
- **method** `void updateScope(@Nonnull StdScope scope, String name, ExecutionContext executionContext)`  
  _public_

