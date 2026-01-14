# server/npc/util/expression/Expression.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/Expression.java`

## Types

### class `Expression`

```java
public class Expression
```

#### Fields

- `CompileContext compileContext`  
  _final_
- `CompileContext compileContext`
- `ExecutionContext executionContext`  
  _final_
- `Lexer<Token> lexer`  
  _final_
- `return lexer`
- `ObjectArrayList objectArrayList`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `ValueType compile(@Nonnull String expression, Scope scope, @Nonnull List<ExecutionContext.Instruction> instructions, boolean fullResolve)`  
  _public_
- **ctor** `compile(expression, scope, fullResolve)`
- **method** `ValueType compile(@Nonnull String expression, Scope compileScope, @Nonnull List<ExecutionContext.Instruction> instructions)`  
  _public_
- **method** `return compile(expression, compileScope, instructions, false)`
- **ctor** `compile(expression, scope, false)`
- **method** `new CompileContext()`
- **method** `new CompileContext()`
- **method** `ValueType compileStatic(@Nonnull String expression, Scope scope, @Nonnull List<ExecutionContext.Instruction> instructions)`  
  _static_
- **method** `ExecutionContext evaluate(@Nonnull String expression, Scope scope)`  
  _public_
- **method** `ExecutionContext execute(@Nonnull List<ExecutionContext.Instruction> instructions, Scope scope)`  
  _public_
- **ctor** `execute(instructions, scope)`
- **method** `ExecutionContext execute(@Nonnull ExecutionContext.Instruction[] instructions, Scope scope)`  
  _public_
- **ctor** `execute(instructions, scope)`
- **ctor** `getExecutionContext()`
- **method** `Lexer<Token> getLexerInstance()`  
  _static_
- **ctor** `getResultType()`
- **ctor** `getResultType()`
- **method** `new ObjectArrayList()`

