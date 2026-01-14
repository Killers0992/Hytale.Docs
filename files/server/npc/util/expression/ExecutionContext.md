# server/npc/util/expression/ExecutionContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/ExecutionContext.java`

## Types

### class `ExecutionContext`

```java
public class ExecutionContext
```

#### Fields

- `double[] array`
- `String[] array`
- `boolean[] array`
- `Instruction BITWISE_AND`  
  _final_
- `Instruction BITWISE_NOT`  
  _final_
- `Instruction BITWISE_OR`  
  _final_
- `Instruction BITWISE_XOR`  
  _final_
- `boolean bool`  
  _public_
- `boolean[] boolArray`  
  _public_
- `BooleanSupplier booleanSupplier`
- `String combatConfig`  
  _protected_
- `Instruction DIVIDE`  
  _final_
- `DoubleSupplier doubleSupplier`
- `Instruction EQUAL`  
  _final_
- `Instruction EQUAL_BOOL`  
  _final_
- `Instruction EXPONENTIATION`  
  _final_
- `Scope.Function function`
- `Instruction GREATER`  
  _final_
- `Instruction GREATER_EQUAL`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `String> interactionVars`
- `ValueType lastPushedType`  
  _protected_
- `Instruction LESS`  
  _final_
- `Instruction LESS_EQUAL`  
  _final_
- `Instruction LOGICAL_AND`  
  _final_
- `Instruction LOGICAL_NOT`  
  _final_
- `Instruction LOGICAL_OR`  
  _final_
- `Instruction MINUS`  
  _final_
- `Instruction MULTIPLY`  
  _final_
- `Instruction NOT_EQUAL`  
  _final_
- `Instruction NOT_EQUAL_BOOL`  
  _final_
- `double number`  
  _public_
- `double[] numberArray`  
  _public_
- `Scope oldScope`
- `return oldScope`
- `Operand op`
- `Operand[] operandStack`  
  _protected_
- `Instruction PLUS`  
  _final_
- `Instruction REMAINDER`  
  _final_
- `Scope scope`  
  _protected_
- `< size`
- `< size`
- `< size`
- `int STACK_GROW_INCREMENT`  
  _final_
- `int stackTop`  
  _protected_
- `String string`  
  _public_
- `String[] stringArray`  
  _public_
- `Supplier<boolean[]> supplier`
- `Supplier<double[]> supplier1`
- `Supplier<String[]> supplier2`
- `Supplier<String> supplier3`
- `ValueType type`  
  _public_
- `Instruction UNARY_MINUS`  
  _final_
- `Instruction UNARY_PLUS`  
  _final_

#### Methods / Constructors

- **ctor** `call(context, numArgs)`
- **ctor** `call(context, numArgs)`
- **ctor** `catch(Throwable t)`
- **ctor** `copyOf(this.operandStack, i + 8)`
- **method** `ValueType execute(@Nonnull List<Instruction> instructions, Scope scope)`  
  _public_
- **method** `return execute(instructions)`
- **method** `ValueType execute(@Nonnull List<Instruction> instructions)`  
  _public_
- **method** `ValueType execute(@Nonnull Instruction[] instructions, Scope scope)`  
  _public_
- **method** `return execute(instructions)`
- **method** `ValueType execute(@Nonnull Instruction[] instructions)`  
  _public_
- **ctor** `execute(this)`
- **method** `void execute(ExecutionContext param1ExecutionContext)`
- **method** `public ExecutionContext(Scope scope)`
- **method** `public ExecutionContext()`
- **ctor** `for(int i = 0; i < this.operandStack.length; i++)`
- **ctor** `for(Instruction instruction : instructions)`
- **ctor** `for(int i = 0; i < size; i++)`
- **ctor** `for(int i = 0; i < size; i++)`
- **ctor** `for(int i = 0; i < size; i++)`
- **method** `Instruction genBooleanPACK(int size)`  
  _static_
- **method** `Instruction genCALL(String ident, int numArgs, @Nullable Scope scope)`  
  _static_
- **method** `Instruction genNumberPACK(int size)`  
  _static_
- **method** `Instruction genPACK(@Nonnull ValueType arrayType, int size)`  
  _static_
- **method** `Instruction genPUSH(String value)`  
  _static_
- **method** `Instruction genPUSH(double value)`  
  _static_
- **method** `Instruction genPUSH(boolean value)`  
  _static_
- **method** `Instruction genPUSH(String[] value)`  
  _static_
- **method** `Instruction genPUSH(double[] value)`  
  _static_
- **method** `Instruction genPUSH(boolean[] value)`  
  _static_
- **method** `Instruction genPUSHEmptyArray()`  
  _static_
- **method** `Instruction genREAD(String ident, @Nonnull ValueType type, @Nullable Scope scope)`  
  _static_
- **method** `Instruction genStringPACK(int size)`  
  _static_
- **method** `return get(0)`
- **method** `Operand get(int index)`  
  _protected_
- **method** `boolean getBoolean(int index)`  
  _public_
- **ctor** `getBoolean(size - i)`
- **method** `boolean[] getBooleanArray(int index)`  
  _public_
- **ctor** `getBooleanArraySupplier(ident)`
- **ctor** `getBooleanSupplier(ident)`
- **method** `String getCombatConfig()`  
  _public_
- **ctor** `getFunction(ident)`
- **method** `int getInt(int index)`  
  _public_
- **method** `String> getInteractionVars()`
- **method** `double getNumber(int index)`  
  _public_
- **ctor** `getNumber(size - i)`
- **method** `double[] getNumberArray(int index)`  
  _public_
- **ctor** `getNumberArraySupplier(ident)`
- **ctor** `getNumberSupplier(ident)`
- **ctor** `getScope()`
- **method** `Scope getScope()`  
  _public_
- **method** `String getString(int index)`  
  _public_
- **ctor** `getString(size - i)`
- **method** `String[] getStringArray(int index)`  
  _public_
- **ctor** `getStringArraySupplier(ident)`
- **ctor** `getStringSupplier(ident)`
- **method** `return getType()`
- **method** `return getType()`
- **method** `ValueType getType()`  
  _public_
- **ctor** `if(this.operandStack.length <= this.stackTop)`
- **ctor** `if(scope == null)`
- **ctor** `if(scope == null)`
- **method** `new IllegalStateException("Failed to execute instruction sequence: ", t)`
- **method** `new MatchException(null, null)`
- **method** `new Operand()`
- **method** `new Operand()`
- **method** `Operand pop()`  
  _protected_
- **ctor** `pop()`
- **method** `String popAsString()`  
  _public_
- **method** `boolean popBoolean()`  
  _public_
- **method** `boolean[] popBooleanArray()`  
  _public_
- **method** `int popInt()`  
  _public_
- **method** `double popNumber()`  
  _public_
- **method** `double[] popNumberArray()`  
  _public_
- **method** `Operand popPush(int popCount)`  
  _protected_
- **method** `void popPush(String value, int popCount)`  
  _public_
- **method** `void popPush(double value, int popCount)`  
  _public_
- **method** `void popPush(int value, int popCount)`  
  _public_
- **method** `void popPush(boolean value, int popCount)`  
  _public_
- **method** `void popPush(String[] value, int popCount)`  
  _public_
- **method** `void popPush(double[] value, int popCount)`  
  _public_
- **method** `void popPush(boolean[] value, int popCount)`  
  _public_
- **ctor** `popPush(array, size)`
- **ctor** `popPush(array, size)`
- **ctor** `popPush(array, size)`
- **method** `void popPushEmptyArray(int popCount)`  
  _public_
- **method** `String popString()`  
  _public_
- **method** `String[] popStringArray()`  
  _public_
- **method** `Operand push()`  
  _protected_
- **method** `void push(String value)`  
  _public_
- **method** `void push(double value)`  
  _public_
- **method** `void push(int value)`  
  _public_
- **method** `void push(boolean value)`  
  _public_
- **method** `void push(String[] value)`  
  _public_
- **method** `void push(double[] value)`  
  _public_
- **method** `void push(boolean[] value)`  
  _public_
- **ctor** `push(value)`
- **ctor** `push(value)`
- **ctor** `push(value)`
- **ctor** `push(value)`
- **ctor** `push(value)`
- **ctor** `push(value)`
- **method** `void pushEmptyArray()`  
  _public_
- **ctor** `reInit(ValueType.STRING)`
- **ctor** `reInit(ValueType.NUMBER)`
- **ctor** `reInit(ValueType.BOOLEAN)`
- **ctor** `reInit(ValueType.STRING_ARRAY)`
- **ctor** `reInit(ValueType.NUMBER_ARRAY)`
- **ctor** `reInit(ValueType.BOOLEAN_ARRAY)`
- **ctor** `reInit(ValueType.EMPTY_ARRAY)`
- **method** `void reInit(ValueType type)`  
  _private_
- **ctor** `requireNonNull(this.scope, "Scope not initialised executing instructions")`
- **ctor** `requireNonNull(instructions, "Instruction sequence is null executing instructions")`
- **ctor** `requireNonNull(this.scope, "Scope not initialised executing instructions")`
- **ctor** `requireNonNull(instructions, "Instruction sequence is null executing instructions")`
- **method** `new RuntimeException("ExecutionContext: Invalid read type")`
- **method** `new RuntimeException("ExecutionContext: Invalid read type")`
- **method** `ValueType set(String value)`  
  _public_
- **method** `ValueType set(double value)`  
  _public_
- **method** `ValueType set(boolean value)`  
  _public_
- **method** `ValueType set(String[] value)`  
  _public_
- **method** `ValueType set(double[] value)`  
  _public_
- **method** `ValueType set(boolean[] value)`  
  _public_
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **ctor** `set(value)`
- **method** `void setCombatConfig(String combatConfig)`  
  _public_
- **method** `ValueType setEmptyArray()`  
  _public_
- **ctor** `setEmptyArray()`
- **ctor** `setEmptyArray()`
- **method** `void setInteractionVars(Map<String, String> interactionVars)`  
  _public_
- **ctor** `setScope(scope)`
- **ctor** `setScope(scope)`
- **method** `Scope setScope(Scope scope)`  
  _public_
- **ctor** `switch(op.type)`
- **ctor** `switch(type)`
- **ctor** `switch(type)`
- **ctor** `switch(arrayType)`
- **ctor** `this(null)`
- **method** `Operand top()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `while(i < this.operandStack.length)`

### class `Operand`

```java
static class Operand
```

#### Fields

- `boolean bool`  
  _public_
- `boolean[] boolArray`  
  _public_
- `double number`  
  _public_
- `double[] numberArray`  
  _public_
- `String string`  
  _public_
- `String[] stringArray`  
  _public_
- `ValueType type`  
  _public_

#### Methods / Constructors

- **ctor** `reInit(ValueType.STRING)`
- **ctor** `reInit(ValueType.NUMBER)`
- **ctor** `reInit(ValueType.BOOLEAN)`
- **ctor** `reInit(ValueType.STRING_ARRAY)`
- **ctor** `reInit(ValueType.NUMBER_ARRAY)`
- **ctor** `reInit(ValueType.BOOLEAN_ARRAY)`
- **ctor** `reInit(ValueType.EMPTY_ARRAY)`
- **method** `void reInit(ValueType type)`  
  _private_
- **method** `ValueType set(String value)`  
  _public_
- **method** `ValueType set(double value)`  
  _public_
- **method** `ValueType set(boolean value)`  
  _public_
- **method** `ValueType set(String[] value)`  
  _public_
- **method** `ValueType set(double[] value)`  
  _public_
- **method** `ValueType set(boolean[] value)`  
  _public_
- **method** `ValueType setEmptyArray()`  
  _public_
- **method** `String toString()`  
  _public_

### interface `Instruction`

```java
static interface Instruction
```

#### Methods / Constructors

- **method** `void execute(ExecutionContext param1ExecutionContext)`

