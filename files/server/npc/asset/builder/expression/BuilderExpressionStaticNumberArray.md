# server/npc/asset/builder/expression/BuilderExpressionStaticNumberArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionStaticNumberArray.java`

## Types

### class `BuilderExpressionStaticNumberArray`

```java
public class BuilderExpressionStaticNumberArray extends BuilderExpression /* */
```

#### Fields

- `double[] array`
- `int[] cachedIntArray`  
  _private_
- `JsonElement element`
- `int i`
- `int i`
- `int i`
- `BuilderExpressionStaticNumberArray INSTANCE_EMPTY`  
  _final_
- `int length`
- `< length`
- `int length`
- `< length`
- `return null`
- `return null`
- `return null`
- `return null`
- `double[] numberArray`  
  _final_
- `JsonPrimitive primitive`
- `int[] result`
- `return result`
- `double[] result`
- `return result`
- `int size`
- `< size`
- `return true`

#### Methods / Constructors

- **method** `void addToScope(String name, @Nonnull StdScope scope)`  
  _public_
- **ctor** `addVar(name, this.numberArray)`
- **method** `new BuilderExpressionStaticNumberArray(ArrayUtil.EMPTY_DOUBLE_ARRAY)`
- **method** `public BuilderExpressionStaticNumberArray(double[] array)`
- **method** `new BuilderExpressionStaticNumberArray(array)`
- **ctor** `changeValue(name, this.numberArray)`
- **ctor** `convertDoubleToIntArray(this.numberArray)`
- **method** `int[] convertDoubleToIntArray(@Nullable double[] source)`  
  _static_
- **method** `double[] convertIntToDoubleArray(@Nullable int[] source)`  
  _static_
- **ctor** `createCacheIfAbsent()`
- **method** `void createCacheIfAbsent()`  
  _private_
- **ctor** `for(int i = 0; i < size; i++)`
- **method** `BuilderExpressionStaticNumberArray fromJSON(@Nonnull JsonArray jsonArray)`  
  _static_
- **ctor** `get(i)`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonPrimitive()`
- **method** `int[] getIntegerArray(ExecutionContext executionContext)`  
  _public_
- **method** `double[] getNumberArray(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _public_
- **ctor** `if(this.cachedIntArray == null)`
- **method** `boolean isStatic()`  
  _public_
- **ctor** `round(source[i])`
- **ctor** `size()`
- **method** `void updateScope(@Nonnull StdScope scope, String name, ExecutionContext executionContext)`  
  _public_

