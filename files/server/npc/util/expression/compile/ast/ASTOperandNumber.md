# server/npc/util/expression/compile/ast/ASTOperandNumber.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperandNumber.java`

## Types

### class `ASTOperandNumber`

```java
public class ASTOperandNumber extends ASTOperand /* */
```

#### Fields

- `double constantNumber`  
  _final_
- `ExecutionContext.Operand op`
- `return op`
- `return true`

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public ASTOperandNumber(@Nonnull Token token, int tokenPosition, double constantNumber)`
- **method** `public ASTOperandNumber(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`
- **method** `double getNumber()`  
  _public_
- **method** `new IllegalArgumentException("Value must be constant: " + identifier)`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `Operand()`
- **ctor** `set(this.constantNumber)`
- **ctor** `super(ValueType.NUMBER, token, tokenPosition)`

