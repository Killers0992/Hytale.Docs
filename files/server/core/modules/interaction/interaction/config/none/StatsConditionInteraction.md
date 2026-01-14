# server/core/modules/interaction/interaction/config/none/StatsConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/StatsConditionInteraction.java`

## Types

### class `StatsConditionInteraction`

```java
public class StatsConditionInteraction extends StatsConditionBaseInteraction
```

#### Fields

- `BuilderCodec<StatsConditionInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Int2FloatMap.Entry cost`
- `EntityStatMap entityStatMapComponent`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `ObjectIterator<Int2FloatMap.Entry> objectIterator`
- `com.hypixel.hytale.protocol.StatsConditionInteraction p`
- `Ref<EntityStore> ref`
- `EntityStatValue stat`
- `float statValue`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean canAfford(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `hasNext()`
- **ctor** `if(this.lessThan)`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `StatsConditionInteraction()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

