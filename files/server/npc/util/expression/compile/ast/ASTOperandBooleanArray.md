# server/npc/util/expression/compile/ast/ASTOperandBooleanArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperandBooleanArray.java`

## Types

### class `ASTOperandBooleanArray`

```java
public class ASTOperandBooleanArray extends ASTOperand /* */
```

#### Fields

- `< argumentCount`
- `boolean[] constantBoolArray`  
  _final_
- `int i`
- `ExecutionContext.Operand op`
- `return op`
- `return true`

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public ASTOperandBooleanArray(@Nonnull Token token, int tokenPosition, boolean[] constantBoolArray)`
- **method** `public ASTOperandBooleanArray(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`
- **method** `public ASTOperandBooleanArray(@Nonnull Token token, int tokenPosition, @Nonnull Stack<AST> operandStack, int firstArgument, int argumentCount)`
- **ctor** `for(int i = 0; i < argumentCount; i++)`
- **ctor** `getBoolean()`
- **method** `new IllegalArgumentException("Value must be constant: " + identifier)`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `Operand()`
- **ctor** `set(this.constantBoolArray)`
- **ctor** `super(ValueType.BOOLEAN_ARRAY, token, tokenPosition)`
- **ctor** `this(token, tokenPosition, new boolean[argumentCount])`

