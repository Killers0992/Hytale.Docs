# server/npc/util/expression/compile/OperatorBinary.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/OperatorBinary.java`

## Types

### class `OperatorBinary`

```java
public class OperatorBinary
```

#### Fields

- `ExecutionContext.Instruction> codeGen`
- `ValueType lhs`  
  _private_
- `return null`
- `return op`
- `OperatorBinary[] operators`  
  _static_
- `ValueType result`  
  _private_
- `ValueType rhs`  
  _private_
- `Token token`  
  _private_

#### Methods / Constructors

- **method** `OperatorBinary findOperator(Token token, ValueType lhs, ValueType rhs)`  
  _static_
- **ctor** `for(OperatorBinary op : operators)`
- **method** `ExecutionContext.Instruction> getCodeGen()`
- **method** `ValueType getResultType()`  
  _public_
- **ctor** `if(op.token == token && op.lhs == lhs && op.rhs == rhs)`
- **method** `OperatorBinary of(Token token, ValueType lhs, ValueType rhs, ValueType result, Function<Scope, ExecutionContext.Instruction> codeGen)`  
  _static_
- **method** `private OperatorBinary(Token token, ValueType lhs, ValueType rhs, ValueType result, Function<Scope, ExecutionContext.Instruction> codeGen)`
- **method** `new OperatorBinary(token, lhs, rhs, result, codeGen)`

