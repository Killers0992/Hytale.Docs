# server/npc/corecomponents/utility/SensorEval.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/SensorEval.java`

## Types

### class `SensorEval`

```java
public class SensorEval extends SensorBase
```

#### Fields

- `CompileContext compileContext`  
  _final_
- `ExecutionContext executionContext`
- `String expression`  
  _final_
- `ExecutionContext.Instruction[] instructions`  
  _protected_
- `ObjectArrayList<ExecutionContext.Instruction> instructions`
- `boolean isValid`  
  _protected_
- `return null`
- `StdScope scope`
- `ValueType valueType`

#### Methods / Constructors

- **ctor** `catch(RuntimeException e)`
- **method** `ValueType compile(@Nonnull String expression, StdScope sensorScope, List<ExecutionContext.Instruction> instructions)`  
  _protected_
- **method** `new CompileContext()`
- **method** `boolean evalBoolean(StdScope sensorScope, @Nonnull ExecutionContext.Instruction[] instructions)`  
  _protected_
- **ctor** `getExecutionContext()`
- **ctor** `getExpression()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getSensorScope()`
- **ctor** `if(valueType != ValueType.BOOLEAN)`
- **method** `new IllegalStateException("Expression must return boolean value")`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `popBoolean()`
- **method** `new RuntimeException("Error evaluating '" + this.expression + "'", e)`
- **method** `public SensorEval(@Nonnull BuilderSensorEval builderSensorEval, @Nonnull BuilderSupport support)`
- **ctor** `toArray(x$0 -> new ExecutionContext.Instruction[x$0])`

