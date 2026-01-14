# server/npc/util/expression/compile/ast/ASTOperandBoolean.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperandBoolean.java`

## Types

### class `ASTOperandBoolean`

```java
public class ASTOperandBoolean extends ASTOperand /* */
```

#### Fields

- `boolean constantBool`  
  _final_
- `ExecutionContext.Operand op`
- `return op`
- `return true`

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public ASTOperandBoolean(@Nonnull Token token, int tokenPosition, boolean value)`
- **method** `public ASTOperandBoolean(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`
- **method** `boolean getBoolean()`  
  _public_
- **method** `new IllegalArgumentException("Value must be constant: " + identifier)`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `Operand()`
- **ctor** `set(this.constantBool)`
- **ctor** `super(ValueType.BOOLEAN, token, tokenPosition)`

