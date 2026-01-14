# builtin/adventure/objectives/interactions/StartObjectiveInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/interactions/StartObjectiveInteraction.java`

## Types

### class `StartObjectiveInteraction`

```java
public class StartObjectiveInteraction extends SimpleInstantInteraction
```

#### Fields

- `ItemStack clonedItemStack`
- `BuilderCodec<StartObjectiveInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `ItemStack itemStack`
- `BsonDocument itemStackMetadata`
- `Objective objective`
- `KeyedCodec<UUID> OBJECTIVE_UUID`  
  _final_
- `ObjectiveTypeSetup objectiveTypeSetup`  
  _protected_
- `UUID objectiveUUID`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **method** `new BsonDocument()`
- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getFromMetadataOrNull(OBJECTIVE_UUID)`
- **ctor** `getHeldItem()`
- **ctor** `getMetadata()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(objectiveUUID == null)`
- **ctor** `if(objective == null)`
- **ctor** `setHeldItem(clonedItemStack)`
- **ctor** `setObjectiveItemStarter(clonedItemStack)`
- **ctor** `startObjective(playerRefComponent, context, itemStack, store)`
- **method** `void startObjective(@Nonnull PlayerRef player, @Nonnull InteractionContext context, @Nonnull ItemStack itemStack, @Nonnull Store<EntityStore> store)`  
  _private_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `withMetadata(itemStackMetadata)`

