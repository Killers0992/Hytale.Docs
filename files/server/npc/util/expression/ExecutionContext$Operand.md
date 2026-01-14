# server/npc/util/expression/ExecutionContext$Operand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/ExecutionContext$Operand.java`

## Types

### class `Operand`

```java
public class Operand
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

