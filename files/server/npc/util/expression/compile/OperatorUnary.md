# server/npc/util/expression/compile/OperatorUnary.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/OperatorUnary.java`

## Types

### class `OperatorUnary`

```java
public class OperatorUnary
```

#### Fields

- `ValueType argument`  
  _private_
- `ExecutionContext.Instruction> codeGen`
- `return null`
- `return op`
- `OperatorUnary[] operators`  
  _static_
- `ValueType result`  
  _private_
- `Token token`  
  _private_

#### Methods / Constructors

- **method** `OperatorUnary findOperator(Token token, ValueType type)`  
  _static_
- **ctor** `for(OperatorUnary op : operators)`
- **method** `ExecutionContext.Instruction> getCodeGen()`
- **method** `ValueType getResultType()`  
  _public_
- **method** `boolean hasCodeGen()`  
  _public_
- **ctor** `if(op.token == token && op.argument == type)`
- **method** `OperatorUnary of(Token token, ValueType argument, ValueType result, Function<Scope, ExecutionContext.Instruction> codeGen)`  
  _static_
- **method** `private OperatorUnary(Token token, ValueType argument, ValueType result, Function<Scope, ExecutionContext.Instruction> codeGen)`
- **method** `new OperatorUnary(token, argument, result, codeGen)`
- **ctor** `return(this.codeGen != null)`

