# server/npc/util/expression/Scope.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/Scope.java`

## Types

### interface `Scope`

```java
public interface Scope
```

#### Fields

- `int i`
- `StringBuilder stringBuilder`

#### Methods / Constructors

- **ctor** `append('@')`
- **method** `void call(ExecutionContext param1ExecutionContext, int param1Int)`
- **method** `String encodeFunctionName(@Nonnull String name, @Nonnull ValueType[] values)`  
  _static_
- **method** `char encodeType(@Nonnull ValueType type)`  
  _static_
- **ctor** `for(int i = 0; i < values.length; i++)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getAsBoolean()`
- **ctor** `getAsDouble()`
- **method** `boolean getBoolean(String name)`  
  _default_
- **method** `boolean[] getBooleanArray(String name)`  
  _default_
- **method** `Supplier<boolean[]> getBooleanArraySupplier(String paramString)`
- **method** `BooleanSupplier getBooleanSupplier(String paramString)`
- **method** `Function getFunction(String paramString)`
- **method** `double getNumber(String name)`  
  _default_
- **method** `double[] getNumberArray(String name)`  
  _default_
- **method** `Supplier<double[]> getNumberArraySupplier(String paramString)`
- **method** `DoubleSupplier getNumberSupplier(String paramString)`
- **method** `String getString(String name)`  
  _default_
- **method** `String[] getStringArray(String name)`  
  _default_
- **method** `Supplier<String[]> getStringArraySupplier(String paramString)`
- **method** `Supplier<String> getStringSupplier(String paramString)`
- **method** `ValueType getType(String paramString)`
- **method** `boolean isConstant(String paramString)`
- **ctor** `switch(type)`
- **ctor** `toString()`

### interface `Function`

```java
static interface Function
```

#### Methods / Constructors

- **method** `void call(ExecutionContext param1ExecutionContext, int param1Int)`

