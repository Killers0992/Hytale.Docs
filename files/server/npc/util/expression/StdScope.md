# server/npc/util/expression/StdScope.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/StdScope.java`

## Types

### class `StdScope`

```java
public class StdScope implements Scope /* */
```

#### Fields

- `SymbolBoolean CONST_BOOLEAN_FALSE`  
  _final_
- `SymbolBoolean CONST_BOOLEAN_TRUE`  
  _final_
- `SymbolBooleanArray CONST_EMPTY_BOOLEAN_ARRAY`  
  _final_
- `SymbolNumberArray CONST_EMPTY_NUMBER_ARRAY`  
  _final_
- `SymbolString CONST_EMPTY_STRING`  
  _final_
- `SymbolStringArray CONST_EMPTY_STRING_ARRAY`  
  _final_
- `SymbolBooleanArray CONST_NULL_BOOLEAN_ARRAY`  
  _final_
- `SymbolNumberArray CONST_NULL_NUMBER_ARRAY`  
  _final_
- `SymbolString CONST_NULL_STRING`  
  _final_
- `SymbolStringArray CONST_NULL_STRING_ARRAY`  
  _final_
- `boolean isConstant`  
  _final_
- `return null`
- `Symbol oldSymbol`
- `Scope parent`  
  _protected_
- `StdScope scope`
- `return scope`
- `Symbol symbol`
- `return symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol symbol`
- `Symbol> symbolTable`
- `return this`
- `Supplier<String> value`  
  _final_
- `DoubleSupplier value`  
  _final_
- `BooleanSupplier value`  
  _final_
- `Supplier<String[]> value`  
  _final_
- `Supplier<double[]> value`  
  _final_
- `Supplier<boolean[]> value`  
  _final_
- `Scope.Function value`  
  _final_
- `ValueType valueType`  
  _final_
- `SymbolBoolean VAR_BOOLEAN_FALSE`  
  _final_
- `SymbolBoolean VAR_BOOLEAN_TRUE`  
  _final_
- `SymbolBooleanArray VAR_EMPTY_BOOLEAN_ARRAY`  
  _final_
- `SymbolNumberArray VAR_EMPTY_NUMBER_ARRAY`  
  _final_
- `SymbolString VAR_EMPTY_STRING`  
  _final_
- `SymbolStringArray VAR_EMPTY_STRING_ARRAY`  
  _final_
- `SymbolBooleanArray VAR_NULL_BOOLEAN_ARRAY`  
  _final_
- `SymbolNumberArray VAR_NULL_NUMBER_ARRAY`  
  _final_
- `SymbolString VAR_NULL_STRING`  
  _final_
- `SymbolStringArray VAR_NULL_STRING_ARRAY`  
  _final_

#### Methods / Constructors

- **method** `void add(String name, Symbol symbol)`  
  _protected_
- **ctor** `add(name, CONST_NULL_STRING)`
- **ctor** `add(name, CONST_EMPTY_STRING)`
- **ctor** `add(name, value ? CONST_BOOLEAN_TRUE : CONST_BOOLEAN_FALSE)`
- **ctor** `add(name, CONST_NULL_STRING_ARRAY)`
- **ctor** `add(name, CONST_EMPTY_STRING_ARRAY)`
- **ctor** `add(name, CONST_NULL_NUMBER_ARRAY)`
- **ctor** `add(name, CONST_EMPTY_NUMBER_ARRAY)`
- **ctor** `add(name, CONST_NULL_BOOLEAN_ARRAY)`
- **ctor** `add(name, CONST_EMPTY_BOOLEAN_ARRAY)`
- **ctor** `add(name, VAR_NULL_STRING)`
- **ctor** `add(name, VAR_EMPTY_STRING)`
- **ctor** `add(name, value ? VAR_BOOLEAN_TRUE : VAR_BOOLEAN_FALSE)`
- **ctor** `add(name, VAR_NULL_STRING_ARRAY)`
- **ctor** `add(name, VAR_EMPTY_STRING_ARRAY)`
- **ctor** `add(name, VAR_NULL_NUMBER_ARRAY)`
- **ctor** `add(name, VAR_EMPTY_NUMBER_ARRAY)`
- **ctor** `add(name, VAR_NULL_BOOLEAN_ARRAY)`
- **ctor** `add(name, VAR_EMPTY_BOOLEAN_ARRAY)`
- **method** `void addBooleanArraySupplier(String name, Supplier<boolean[]> value)`  
  _public_
- **method** `void addConst(String name, @Nullable String value)`  
  _public_
- **method** `void addConst(String name, double value)`  
  _public_
- **method** `void addConst(String name, boolean value)`  
  _public_
- **method** `void addConst(String name, @Nullable String[] value)`  
  _public_
- **method** `void addConst(String name, @Nullable double[] value)`  
  _public_
- **method** `void addConst(String name, @Nullable boolean[] value)`  
  _public_
- **method** `void addConstEmptyArray(String name)`  
  _public_
- **method** `void addDoubleArraySupplier(String name, Supplier<double[]> value)`  
  _public_
- **method** `void addInvariant(@Nonnull String name, Scope.Function function, ValueType returnType, @Nonnull ValueType... argumentTypes)`  
  _public_
- **method** `void addStringArraySupplier(String name, Supplier<String[]> value)`  
  _public_
- **method** `void addSupplier(String name, Supplier<String> value)`  
  _public_
- **method** `void addSupplier(String name, DoubleSupplier value)`  
  _public_
- **method** `void addSupplier(String name, BooleanSupplier value)`  
  _public_
- **method** `void addVar(String name, @Nullable String value)`  
  _public_
- **method** `void addVar(String name, double value)`  
  _public_
- **method** `void addVar(String name, boolean value)`  
  _public_
- **method** `void addVar(String name, @Nullable String[] value)`  
  _public_
- **method** `void addVar(String name, @Nullable double[] value)`  
  _public_
- **method** `void addVar(String name, @Nullable boolean[] value)`  
  _public_
- **method** `void addVariant(@Nonnull String name, Scope.Function function, ValueType returnType, @Nonnull ValueType... argumentTypes)`  
  _public_
- **method** `void changeValue(String name, @Nullable String value)`  
  _public_
- **method** `void changeValue(String name, double value)`  
  _public_
- **method** `void changeValue(String name, boolean value)`  
  _public_
- **method** `void changeValue(String name, @Nullable String[] value)`  
  _public_
- **method** `void changeValue(String name, @Nullable double[] value)`  
  _public_
- **method** `void changeValue(String name, @Nullable boolean[] value)`  
  _public_
- **method** `void changeValueToEmptyArray(String name)`  
  _public_
- **method** `StdScope copyOf(@Nonnull StdScope other)`  
  _static_
- **ctor** `forEach(this::add)`
- **method** `Symbol get(String name)`  
  _protected_
- **ctor** `get(name)`
- **method** `Symbol get(String name, ValueType valueType)`  
  _protected_
- **ctor** `get(name)`
- **ctor** `get(name, symbol.valueType)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **method** `Supplier<boolean[]> getBooleanArraySupplier(String name)`  
  _public_
- **ctor** `getBooleanArraySupplier(name)`
- **method** `BooleanSupplier getBooleanSupplier(String name)`  
  _public_
- **ctor** `getBooleanSupplier(name)`
- **method** `Scope.Function getFunction(String name)`  
  _public_
- **ctor** `getFunction(name)`
- **method** `Supplier<double[]> getNumberArraySupplier(String name)`  
  _public_
- **ctor** `getNumberArraySupplier(name)`
- **method** `DoubleSupplier getNumberSupplier(String name)`  
  _public_
- **ctor** `getNumberSupplier(name)`
- **method** `Supplier<String[]> getStringArraySupplier(String name)`  
  _public_
- **ctor** `getStringArraySupplier(name)`
- **method** `Supplier<String> getStringSupplier(String name)`  
  _public_
- **ctor** `getStringSupplier(name)`
- **method** `ValueType getType(String name)`  
  _public_
- **ctor** `getType(name)`
- **ctor** `if(value == null)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(symbol == null)`
- **ctor** `if(oldSymbol.isConstant)`
- **ctor** `if(symbol.isConstant)`
- **ctor** `if(value == null)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(value == null)`
- **method** `else if(value.length == 0)`
- **ctor** `if(symbol.isConstant)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol instanceof SymbolString)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol instanceof SymbolNumber)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol instanceof SymbolBoolean)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol.valueType == ValueType.EMPTY_ARRAY)`
- **ctor** `if(symbol instanceof SymbolStringArray)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol.valueType == ValueType.EMPTY_ARRAY)`
- **ctor** `if(symbol instanceof SymbolNumberArray)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol.valueType == ValueType.EMPTY_ARRAY)`
- **ctor** `if(symbol instanceof SymbolBooleanArray)`
- **ctor** `if(symbol == null)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(symbol instanceof SymbolFunction)`
- **ctor** `if(symbol != null)`
- **ctor** `if(this.parent == null)`
- **ctor** `if(symbol != null)`
- **ctor** `if(this.parent != null)`
- **method** `new IllegalStateException("Trying to add symbol twice to scope " + name)`
- **method** `new IllegalStateException("Can't find symbol " + name + " in symbol table")`
- **method** `new IllegalStateException("Can't replace a constant in symbol table: " + name)`
- **method** `new IllegalStateException("Can't replace a variable with a constant: " + name)`
- **method** `new IllegalStateException("Can't replace a constant in symbol table: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `new IllegalStateException("Symbol is not a string: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `new IllegalStateException("Symbol is not a number: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `new IllegalStateException("Symbol is not a boolean: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `new IllegalStateException("Symbol is not a string array: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `new IllegalStateException("Symbol is not a number array: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `new IllegalStateException("Symbol is not a boolean array: " + name)`
- **method** `new IllegalStateException("Unable to find function: " + name)`
- **method** `new IllegalStateException("Symbol is not a function: " + name)`
- **method** `new IllegalStateException("Unable to find symbol: " + name)`
- **method** `boolean isConstant(String name)`  
  _public_
- **ctor** `isConstant(name)`
- **method** `StdScope merge(@Nonnull StdScope other)`  
  _public_
- **ctor** `merge(second)`
- **method** `StdScope mergeScopes(@Nonnull StdScope first, @Nonnull StdScope second)`  
  _static_
- **ctor** `mergeSymbols(other)`
- **ctor** `mergeSymbols(other)`
- **method** `void mergeSymbols(@Nonnull StdScope other)`  
  _protected_
- **ctor** `put(name, symbol)`
- **ctor** `put(name, symbol)`
- **ctor** `put(name, VAR_EMPTY_NUMBER_ARRAY)`
- **ctor** `put(name, VAR_EMPTY_STRING_ARRAY)`
- **ctor** `put(name, VAR_EMPTY_BOOLEAN_ARRAY)`
- **method** `void replace(String name, @Nonnull Symbol symbol)`  
  _protected_
- **ctor** `replace(name, VAR_NULL_STRING)`
- **ctor** `replace(name, VAR_EMPTY_STRING)`
- **ctor** `replace(name, value ? VAR_BOOLEAN_TRUE : VAR_BOOLEAN_FALSE)`
- **ctor** `replace(name, VAR_NULL_STRING_ARRAY)`
- **ctor** `replace(name, VAR_EMPTY_STRING_ARRAY)`
- **ctor** `replace(name, VAR_NULL_NUMBER_ARRAY)`
- **ctor** `replace(name, VAR_EMPTY_NUMBER_ARRAY)`
- **ctor** `replace(name, VAR_NULL_BOOLEAN_ARRAY)`
- **ctor** `replace(name, VAR_EMPTY_BOOLEAN_ARRAY)`
- **method** `public StdScope(Scope parent)`
- **method** `new StdScope(other.parent)`
- **ctor** `super(isConstant, ValueType.STRING)`
- **ctor** `super(isConstant, ValueType.NUMBER)`
- **ctor** `super(isConstant, ValueType.BOOLEAN)`
- **ctor** `super(isConstant, ValueType.STRING_ARRAY)`
- **ctor** `super(isConstant, ValueType.NUMBER_ARRAY)`
- **ctor** `super(isConstant, ValueType.BOOLEAN_ARRAY)`
- **ctor** `super(isConstant, returnType)`
- **ctor** `switch(symbol.valueType)`
- **method** `public Symbol(boolean isConstant, ValueType valueType)`
- **method** `public SymbolBoolean(boolean isConstant, BooleanSupplier value)`
- **method** `public SymbolBooleanArray(boolean isConstant, Supplier<boolean[]> value)`
- **method** `public SymbolFunction(boolean isConstant, ValueType returnType, Scope.Function value)`
- **method** `public SymbolNumber(boolean isConstant, DoubleSupplier value)`
- **method** `public SymbolNumberArray(boolean isConstant, Supplier<double[]> value)`
- **method** `public SymbolString(boolean isConstant, Supplier<String> value)`
- **method** `public SymbolStringArray(boolean isConstant, Supplier<String[]> value)`

### class `Symbol`

```java
static class Symbol
```

#### Fields

- `boolean isConstant`  
  _final_
- `ValueType valueType`  
  _final_

#### Methods / Constructors

- **method** `public Symbol(boolean isConstant, ValueType valueType)`

### class `SymbolString`

```java
static class SymbolString extends Symbol
```

#### Fields

- `Supplier<String> value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, ValueType.STRING)`
- **method** `public SymbolString(boolean isConstant, Supplier<String> value)`

### class `SymbolNumber`

```java
static class SymbolNumber extends Symbol
```

#### Fields

- `DoubleSupplier value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, ValueType.NUMBER)`
- **method** `public SymbolNumber(boolean isConstant, DoubleSupplier value)`

### class `SymbolBoolean`

```java
static class SymbolBoolean extends Symbol
```

#### Fields

- `BooleanSupplier value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, ValueType.BOOLEAN)`
- **method** `public SymbolBoolean(boolean isConstant, BooleanSupplier value)`

### class `SymbolStringArray`

```java
static class SymbolStringArray extends Symbol
```

#### Fields

- `Supplier<String[]> value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, ValueType.STRING_ARRAY)`
- **method** `public SymbolStringArray(boolean isConstant, Supplier<String[]> value)`

### class `SymbolNumberArray`

```java
static class SymbolNumberArray extends Symbol
```

#### Fields

- `Supplier<double[]> value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, ValueType.NUMBER_ARRAY)`
- **method** `public SymbolNumberArray(boolean isConstant, Supplier<double[]> value)`

### class `SymbolBooleanArray`

```java
static class SymbolBooleanArray extends Symbol
```

#### Fields

- `Supplier<boolean[]> value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, ValueType.BOOLEAN_ARRAY)`
- **method** `public SymbolBooleanArray(boolean isConstant, Supplier<boolean[]> value)`

### class `SymbolFunction`

```java
static class SymbolFunction extends Symbol
```

#### Fields

- `Scope.Function value`  
  _final_

#### Methods / Constructors

- **ctor** `super(isConstant, returnType)`
- **method** `public SymbolFunction(boolean isConstant, ValueType returnType, Scope.Function value)`

