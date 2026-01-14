# builtin/adventure/memories/interactions/SetMemoriesCapacityInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/interactions/SetMemoriesCapacityInteraction.java`

## Types

### class `SetMemoriesCapacityInteraction`

```java
public class SetMemoriesCapacityInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `int capacity`  
  _private_
- `BuilderCodec<SetMemoriesCapacityInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `PlayerMemories memoriesComponent`
- `PacketHandler playerConnection`
- `PlayerRef playerRefComponent`
- `int previousCapacity`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getMemoriesCapacity()`
- **ctor** `getPacketHandler()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(previousCapacity <= 0)`
- **ctor** `setMemoriesCapacity(this.capacity)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

