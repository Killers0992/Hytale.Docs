# server/npc/util/expression/compile/CompileContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/CompileContext.java`

## Types

### class `CompileContext`

```java
public class CompileContext implements Parser.ParsedTokenConsumer /* */
```

#### Fields

- `AST ast`
- `ExecutionContext executionContext`  
  _final_
- `List<ExecutionContext.Instruction> instructions`  
  _private_
- `Scope oldScope`
- `Stack<AST> operandStack`  
  _final_
- `Parser parser`  
  _final_
- `ValueType resultType`  
  _private_
- `Scope saveScope`
- `Scope scope`  
  _private_
- `ValueType valueType`
- `return valueType`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **method** `void checkResultType(ValueType type)`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `ValueType compile(@Nonnull String expression, Scope compileScope, boolean fullResolve)`  
  _public_
- **method** `ValueType compile(@Nonnull String expression, Scope compileScope, boolean fullResolve, List<ExecutionContext.Instruction> instructions)`  
  _public_
- **ctor** `compile(expression, fullResolve)`
- **method** `ValueType compile(@Nonnull String expression, boolean fullResolve)`  
  _public_
- **method** `return compile0(expression, compileScope, fullResolve, null)`
- **ctor** `compile0(expression, compileScope, fullResolve, instructions)`
- **method** `ValueType compile0(@Nonnull String expression, Scope compileScope, boolean fullResolve, List<ExecutionContext.Instruction> instructions)`  
  _protected_
- **method** `public CompileContext()`
- **method** `public CompileContext(Scope scope)`
- **method** `void done()`  
  _public_
- **method** `new ExecutionContext()`
- **ctor** `fromParsedFunction(argumentCount, this)`
- **ctor** `fromParsedOperator(operator, this)`
- **ctor** `fromParsedTuple(openingToken, argumentCount, this)`
- **ctor** `genCode(this.instructions, fullResolve ? this.scope : null)`
- **method** `ExecutionContext.Operand getAsOperand()`  
  _public_
- **method** `ExecutionContext getExecutionContext()`  
  _public_
- **ctor** `getFirst()`
- **method** `List<ExecutionContext.Instruction> getInstructions()`  
  _public_
- **method** `Stack<AST> getOperandStack()`  
  _public_
- **method** `ValueType getResultType()`  
  _public_
- **method** `Scope getScope()`  
  _public_
- **ctor** `if(this.instructions == null)`
- **ctor** `if(type != this.resultType)`
- **method** `new IllegalArgumentException("There must be 1 element on stack to get as operand")`
- **method** `new IllegalArgumentException("Result type can't be void")`
- **method** `new IllegalArgumentException("Compiled expression result type can't be void")`
- **method** `new IllegalStateException("Need exactly one returned value in expression")`
- **method** `new ObjectArrayList()`
- **ctor** `parse(expression, this)`
- **method** `void processFunction(int argumentCount)`  
  _public_
- **method** `void processOperator(@Nonnull Parser.ParsedToken operator)`  
  _public_
- **method** `void processTuple(@Nonnull Parser.ParsedToken openingToken, int argumentCount)`  
  _public_
- **method** `void pushOperand(@Nonnull Parser.ParsedToken parsedToken)`  
  _public_
- **ctor** `setInstructions(null)`
- **ctor** `setInstructions(instructions)`
- **method** `void setInstructions(List<ExecutionContext.Instruction> instructionList)`  
  _public_
- **ctor** `setScope(compileScope)`
- **ctor** `setScope(oldScope)`
- **ctor** `this()`

