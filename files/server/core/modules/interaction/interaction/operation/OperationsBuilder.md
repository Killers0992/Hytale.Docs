# server/core/modules/interaction/interaction/operation/OperationsBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/operation/OperationsBuilder.java`

## Types

### class `OperationsBuilder`

```java
public class OperationsBuilder
```

### class `LabelOperation`

```java
final class LabelOperation extends Record implements Operation, Operation.NestedOperation
```

#### Fields

- `Operation inner`  
  _final_
- `Label[] labels`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `InteractionRules getRules()`  
  _public_
- **ctor** `getRules()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getWaitForDataFrom()`
- **method** `void handle(@Nonnull Ref<EntityStore> ref, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context)`  
  _public_
- **ctor** `handle(ref, firstRun, time, type, context)`
- **method** `int hashCode()`  
  _final_
- **method** `Operation inner()`  
  _public_
- **method** `private LabelOperation(Operation inner, Label[] labels)`
- **method** `Label[] labels()`  
  _public_
- **ctor** `setLabels(this.labels)`
- **ctor** `setLabels(this.labels)`
- **ctor** `setLabels(this.labels)`
- **method** `void simulateTick(@Nonnull Ref<EntityStore> ref, @Nonnull LivingEntity entity, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _public_
- **ctor** `simulateTick(ref, entity, firstRun, time, type, context, cooldownHandler)`
- **method** `void tick(@Nonnull Ref<EntityStore> ref, @Nonnull LivingEntity entity, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _public_
- **ctor** `tick(ref, entity, firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_

