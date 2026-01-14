# server/core/modules/interaction/interaction/operation/Operation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/operation/Operation.java`

## Types

### interface `Operation`

```java
public interface Operation
```

#### Fields

- `return null`
- `Operation op`
- `return op`

#### Methods / Constructors

- **ctor** `emptyMap()`
- **method** `Operation getInnerOperation()`  
  _default_
- **method** `InteractionRules getRules()`  
  _default_
- **method** `Int2ObjectMap<IntSet> getTags()`  
  _default_
- **method** `WaitForDataFrom getWaitForDataFrom()`
- **method** `void handle(@Nonnull Ref<EntityStore> ref, boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context)`  
  _default_
- **ctor** `inner()`
- **method** `Operation inner()`
- **method** `void simulateTick(@Nonnull Ref<EntityStore> paramRef, @Nonnull LivingEntity paramLivingEntity, boolean paramBoolean, float paramFloat, @Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nonnull CooldownHandler paramCooldownHandler)`
- **method** `void tick(@Nonnull Ref<EntityStore> paramRef, @Nonnull LivingEntity paramLivingEntity, boolean paramBoolean, float paramFloat, @Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nonnull CooldownHandler paramCooldownHandler)`
- **ctor** `while(op instanceof NestedOperation)`

### interface `NestedOperation`

```java
static interface NestedOperation
```

#### Methods / Constructors

- **method** `Operation inner()`

