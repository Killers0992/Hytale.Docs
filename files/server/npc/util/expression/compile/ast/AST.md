# server/npc/util/expression/compile/ast/AST.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/AST.java`

## Types

### class `AST`

```java
abstract class AST
```

#### Fields

- `ExecutionContext.Instruction> codeGen`
- `AST parent`  
  _private_
- `Token token`  
  _final_
- `int tokenPosition`  
  _final_
- `ValueType valueType`  
  _final_

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public AST(@Nonnull ValueType valueType, @Nonnull Token token, int tokenPosition)`
- **method** `ValueType genCode(@Nonnull List<ExecutionContext.Instruction> list, Scope scope)`  
  _public_
- **method** `boolean getBoolean()`  
  _public_
- **method** `ExecutionContext.Instruction> getCodeGen()`
- **method** `double getNumber()`  
  _public_
- **method** `AST getParent()`  
  _public_
- **method** `String getString()`  
  _public_
- **method** `Token getToken()`  
  _public_
- **method** `int getTokenPosition()`  
  _public_
- **method** `ValueType getValueType()`  
  _public_
- **method** `return getValueType()`
- **method** `return getValueType()`
- **method** `new IllegalStateException("AST: Cannot be returned as operand")`
- **method** `new IllegalStateException("AST: Cannot return string")`
- **method** `new IllegalStateException("AST: Cannot return boolean")`
- **method** `new IllegalStateException("AST: Cannot return number")`
- **method** `boolean isConstant()`  
  _abstract_
- **ctor** `requireNonNull(valueType, "ValueType can't be null")`
- **ctor** `requireNonNull(token, "Token can't be null")`
- **method** `ValueType returnType()`  
  _public_
- **method** `void setParent(AST parent)`  
  _public_

