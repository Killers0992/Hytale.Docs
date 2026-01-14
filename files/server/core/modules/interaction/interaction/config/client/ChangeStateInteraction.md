# server/core/modules/interaction/interaction/config/client/ChangeStateInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ChangeStateInteraction.java`

## Types

### class `ChangeStateInteraction`

```java
public class ChangeStateInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `WorldChunk chunk`
- `BuilderCodec<ChangeStateInteraction> CODEC`  
  _final_
- `BlockType current`
- `String currentState`
- `BlockType interactionStateBlock`
- `String newBlock`
- `int newBlockId`
- `BlockType newBlockType`
- `String newState`
- `com.hypixel.hytale.protocol.ChangeStateInteraction p`
- `Ref<EntityStore> ref`
- `int rotation`
- `int SET_SETTINGS`  
  _final_
- `int settings`
- `int soundEventIndex`
- `String> stateKeys`
- `boolean updateBlockState`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ChangeStateInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(currentState)`
- **ctor** `getAsset(newBlockId)`
- **ctor** `getBlockForState(newState)`
- **ctor** `getBlockKeyForState(newState)`
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getEntity()`
- **ctor** `getIndex(newBlock)`
- **ctor** `getInteractionSoundEventIndex()`
- **ctor** `getRotationIndex(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getStateForBlock(current)`
- **ctor** `if(newState != null)`
- **ctor** `if(newBlock != null)`
- **ctor** `if(newBlockId == Integer.MIN_VALUE)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

