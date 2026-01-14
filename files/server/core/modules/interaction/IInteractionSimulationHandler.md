# server/core/modules/interaction/IInteractionSimulationHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/IInteractionSimulationHandler.java`
- **Package:** `com.hypixel.hytale.server.core.modules.interaction`

## Imports

- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.protocol.InteractionType`
- `com.hypixel.hytale.server.core.entity.InteractionContext`
- `com.hypixel.hytale.server.core.modules.interaction.interaction.CooldownHandler`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`

## Types

### interface `IInteractionSimulationHandler`

```java
public interface IInteractionSimulationHandler
```

#### Methods / Constructors

- **method** `float getChargeValue(boolean paramBoolean, float paramFloat, InteractionType paramInteractionType, InteractionContext paramInteractionContext, Ref<EntityStore> paramRef, CooldownHandler paramCooldownHandler)`
- **method** `boolean isCharging(boolean paramBoolean, float paramFloat, InteractionType paramInteractionType, InteractionContext paramInteractionContext, Ref<EntityStore> paramRef, CooldownHandler paramCooldownHandler)`
- **method** `void setState(InteractionType paramInteractionType, boolean paramBoolean)`
- **method** `boolean shouldCancelCharging(boolean paramBoolean, float paramFloat, InteractionType paramInteractionType, InteractionContext paramInteractionContext, Ref<EntityStore> paramRef, CooldownHandler paramCooldownHandler)`

