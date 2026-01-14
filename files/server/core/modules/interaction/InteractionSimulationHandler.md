# server/core/modules/interaction/InteractionSimulationHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/InteractionSimulationHandler.java`

## Types

### class `InteractionSimulationHandler`

```java
public class InteractionSimulationHandler implements IInteractionSimulationHandler
```

#### Fields

- `return false`
- `boolean[] isDown`  
  _final_
- `return time`

#### Methods / Constructors

- **method** `float getChargeValue(boolean firstRun, float time, InteractionType type, InteractionContext context, Ref<EntityStore> ref, CooldownHandler cooldownHandler)`  
  _public_
- **method** `boolean isCharging(boolean firstRun, float time, @Nonnull InteractionType type, InteractionContext context, Ref<EntityStore> ref, CooldownHandler cooldownHandler)`  
  _public_
- **method** `void setState(@Nonnull InteractionType type, boolean state)`  
  _public_
- **method** `boolean shouldCancelCharging(boolean firstRun, float time, InteractionType type, InteractionContext context, Ref<EntityStore> ref, CooldownHandler cooldownHandler)`  
  _public_

