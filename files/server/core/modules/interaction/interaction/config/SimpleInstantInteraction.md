# server/core/modules/interaction/interaction/config/SimpleInstantInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/SimpleInstantInteraction.java`

## Types

### class `SimpleInstantInteraction`

```java
abstract class SimpleInstantInteraction extends SimpleInteraction /* */
```

#### Fields

- `BuilderCodec<SimpleInstantInteraction> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `firstRun(type, context, cooldownHandler)`
- **method** `void firstRun(@Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nonnull CooldownHandler paramCooldownHandler)`  
  _abstract_
- **ctor** `firstRun(type, context, cooldownHandler)`
- **method** `public SimpleInstantInteraction(String id)`
- **method** `protected SimpleInstantInteraction()`
- **ctor** `simulateFirstRun(type, context, cooldownHandler)`
- **method** `void simulateFirstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `super(id)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

