# server/core/modules/interaction/interaction/config/none/ConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/ConditionInteraction.java`

## Types

### class `ConditionInteraction`

```java
public class ConditionInteraction extends SimpleInteraction /* */
```

#### Fields

- `BuilderCodec<ConditionInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Boolean crouching`  
  _private_
- `Boolean flying`  
  _private_
- `Boolean jumping`  
  _private_
- `MovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `com.hypixel.hytale.protocol.ConditionInteraction p`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `GameMode requiredGameMode`  
  _private_
- `Boolean running`  
  _private_
- `boolean success`
- `Boolean swimming`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ConditionInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getMovementStates()`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

