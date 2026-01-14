# server/npc/util/expression/compile/ast/ASTOperandNumberArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperandNumberArray.java`

## Types

### class `ASTOperandNumberArray`

```java
public class ASTOperandNumberArray extends ASTOperand /* */
```

#### Fields

- `< argumentCount`
- `double[] constantNumberArray`  
  _final_
- `int i`
- `ExecutionContext.Operand op`
- `return op`
- `return true`

#### Methods / Constructors

- **method** `ExecutionContext.Operand asOperand()`  
  _public_
- **method** `public ASTOperandNumberArray(@Nonnull Token token, int tokenPosition, double[] constantNumberArray)`
- **method** `public ASTOperandNumberArray(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`
- **method** `public ASTOperandNumberArray(@Nonnull Token token, int tokenPosition, @Nonnull Stack<AST> operandStack, int firstArgument, int argumentCount)`
- **ctor** `for(int i = 0; i < argumentCount; i++)`
- **ctor** `getNumber()`
- **method** `new IllegalArgumentException("Value must be constant: " + identifier)`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `Operand()`
- **ctor** `set(this.constantNumberArray)`
- **ctor** `super(ValueType.NUMBER_ARRAY, token, tokenPosition)`
- **ctor** `this(token, tokenPosition, new double[argumentCount])`

