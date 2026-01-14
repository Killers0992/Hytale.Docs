# server/npc/instructions/InstructionRandomized.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/InstructionRandomized.java`

## Types

### class `InstructionRandomized`

```java
public class InstructionRandomized extends Instruction
```

#### Fields

- `InstructionHolder current`  
  _protected_
- `InstructionHolder[] EMPTY_ARRAY`  
  _final_
- `double[] executeTimeRange`
- `Instruction instruction`
- `Instruction instruction`  
  _final_
- `WeightedMap.Builder<InstructionHolder> mapBuilder`
- `double maxExecuteTime`  
  _final_
- `double minExecuteTime`  
  _final_
- `ThreadLocalRandom random`
- `boolean resetOnStateChange`  
  _final_
- `double timeout`  
  _protected_
- `IWeightedMap<InstructionHolder> weightedInstructionMap`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **ctor** `clearOnce()`
- **ctor** `current()`
- **method** `void execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, dt, store)`
- **ctor** `for(Instruction instruction : instructionList)`
- **ctor** `getExecuteFor(support)`
- **ctor** `getResetOnStateChange(support)`
- **ctor** `if(this.timeout <= 0.0D || this.current == null)`
- **method** `protected InstructionHolder(Instruction instruction)`
- **method** `public InstructionRandomized(@Nonnull BuilderInstructionRandomized builder, Sensor sensor, @Nonnull Instruction[] instructionList, @Nonnull BuilderSupport support)`
- **ctor** `onCompleted(role)`
- **ctor** `onMatched(role)`
- **ctor** `randomRange(this.minExecuteTime, this.maxExecuteTime)`
- **method** `void reset()`  
  _public_

### class `InstructionHolder`

```java
static class InstructionHolder
```

#### Fields

- `InstructionHolder[] EMPTY_ARRAY`  
  _final_
- `Instruction instruction`  
  _final_

#### Methods / Constructors

- **method** `protected InstructionHolder(Instruction instruction)`

