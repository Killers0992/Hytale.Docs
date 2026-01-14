# builtin/npccombatactionevaluator/corecomponents/ActionAddToTargetMemory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/corecomponents/ActionAddToTargetMemory.java`

## Types

### class `ActionAddToTargetMemory`

```java
public class ActionAddToTargetMemory extends ActionBase
```

#### Fields

- `Int2FloatOpenHashMap hostiles`
- `Ref<EntityStore> target`
- `TargetMemory> TARGET_MEMORY`
- `TargetMemory targetMemory`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionAddToTargetMemory(@Nonnull BuilderActionAddToTargetMemory builder)`
- **ctor** `add(target)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getComponent(ref, TARGET_MEMORY)`
- **ctor** `getComponentType()`
- **ctor** `getKnownHostiles()`
- **ctor** `getTarget()`

