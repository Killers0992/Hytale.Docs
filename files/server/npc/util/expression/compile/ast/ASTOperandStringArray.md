# server/npc/util/expression/compile/ast/ASTOperandStringArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperandStringArray.java`

## Types

### class `ASTOperandStringArray`

```java
public class ASTOperandStringArray extends ASTOperand /* */
```

#### Fields

- `< argumentCount`
- `String[] constantStringArray`  
  _final_
- `int i`
- `ExecutionContext.Operand op`
- `return op`
- `return true`

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public ASTOperandStringArray(@Nonnull Token token, int tokenPosition, String[] constantStringArray)`
- **method** `public ASTOperandStringArray(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`
- **method** `public ASTOperandStringArray(@Nonnull Token token, int tokenPosition, @Nonnull Stack<AST> operandStack, int firstArgument, int argumentCount)`
- **ctor** `for(int i = 0; i < argumentCount; i++)`
- **ctor** `getString()`
- **method** `new IllegalArgumentException("Value must be constant: " + identifier)`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `Operand()`
- **ctor** `set(this.constantStringArray)`
- **ctor** `super(ValueType.STRING_ARRAY, token, tokenPosition)`
- **ctor** `this(token, tokenPosition, new String[argumentCount])`

