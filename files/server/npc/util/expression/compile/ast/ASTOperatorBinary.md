# server/npc/util/expression/compile/ast/ASTOperatorBinary.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperatorBinary.java`

## Types

### class `ASTOperatorBinary`

```java
public class ASTOperatorBinary extends ASTOperator /* */
```

#### Fields

- `ExecutionContext executionContext`
- `return false`
- `List<ExecutionContext.Instruction> instructionList`
- `AST lhs`
- `Stack<AST> operandStack`
- `OperatorBinary operatorBinary`
- `ValueType ret`
- `AST rhs`

#### Methods / Constructors

- **ctor** `addArgument(lhs)`
- **ctor** `addArgument(rhs)`
- **method** `public ASTOperatorBinary(@Nonnull OperatorBinary operatorBinary, @Nonnull Token token, int tokenPosition, @Nonnull AST lhs, @Nonnull AST rhs)`
- **ctor** `catch(NoSuchElementException e)`
- **ctor** `clear()`
- **ctor** `execute(instructionList)`
- **method** `void fromBinaryOperator(@Nonnull Parser.ParsedToken operator, @Nonnull CompileContext compileContext)`  
  _static_
- **ctor** `genCode(instructionList, null)`
- **ctor** `genCode(instructionList, null)`
- **ctor** `getCodeGen()`
- **ctor** `getExecutionContext()`
- **ctor** `getInstructions()`
- **ctor** `getOperandStack()`
- **ctor** `if(operatorBinary == null)`
- **ctor** `if(ret == ValueType.VOID)`
- **method** `new IllegalStateException("Failed to evaluate constant binary AST")`
- **method** `boolean isConstant()`  
  _public_
- **method** `new ParseException("Not enough operands for operator '" + operator.tokenString, operator.tokenPosition)`
- **ctor** `pop()`
- **ctor** `pop()`

