# server/npc/interactions/NPCInteractionSimulationHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/interactions/NPCInteractionSimulationHandler.java`

## Types

### class `NPCInteractionSimulationHandler`

```java
public class NPCInteractionSimulationHandler implements IInteractionSimulationHandler /* */
```

#### Fields

- `return false`
- `float requestedChargeTime`  
  _private_

#### Methods / Constructors

- **method** `float getChargeValue(boolean firstRun, float time, InteractionType type, InteractionContext context, Ref<EntityStore> ref, CooldownHandler cooldownHandler)`  
  _public_
- **method** `boolean isCharging(boolean firstRun, float time, InteractionType type, InteractionContext context, Ref<EntityStore> ref, CooldownHandler cooldownHandler)`  
  _public_
- **method** `void requestChargeTime(float chargeTime)`  
  _public_
- **ctor** `return(time < this.requestedChargeTime)`
- **method** `void setState(InteractionType type, boolean state)`  
  _public_
- **method** `boolean shouldCancelCharging(boolean firstRun, float time, InteractionType type, InteractionContext context, Ref<EntityStore> ref, CooldownHandler cooldownHandler)`  
  _public_

