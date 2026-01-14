# server/core/modules/interaction/interaction/config/server/ChangeStatInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/ChangeStatInteraction.java`

## Types

### class `ChangeStatInteraction`

```java
public class ChangeStatInteraction extends ChangeStatBaseInteraction
```

#### Fields

- `BuilderCodec<ChangeStatInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `EntityStatMap entityStatMapComponent`
- `com.hypixel.hytale.protocol.ChangeStatInteraction p`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ChangeStatInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `processStatChanges(EntityStatMap.Predictable.SELF, this.entityStats, this.valueType, this.changeStatBehaviour)`
- **ctor** `toProtocol()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

