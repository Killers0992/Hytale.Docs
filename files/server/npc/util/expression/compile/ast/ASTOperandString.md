# server/npc/util/expression/compile/ast/ASTOperandString.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperandString.java`

## Types

### class `ASTOperandString`

```java
public class ASTOperandString extends ASTOperand /* */
```

#### Fields

- `String constantString`  
  _final_
- `ExecutionContext.Operand op`
- `return op`
- `return true`

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public ASTOperandString(@Nonnull Token token, int tokenPosition, String constantString)`
- **method** `public ASTOperandString(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`
- **method** `String getString()`  
  _public_
- **method** `new IllegalArgumentException("Value must be constant: " + identifier)`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `Operand()`
- **ctor** `set(this.constantString)`
- **ctor** `super(ValueType.STRING, token, tokenPosition)`

