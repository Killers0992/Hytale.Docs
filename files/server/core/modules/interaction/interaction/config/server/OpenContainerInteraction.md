# server/core/modules/interaction/interaction/config/server/OpenContainerInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/OpenContainerInteraction.java`

## Types

### class `OpenContainerInteraction`

```java
public class OpenContainerInteraction extends SimpleBlockInteraction
```

#### Fields

- `BlockType blockType`
- `WorldChunk chunk`
- `BuilderCodec<OpenContainerInteraction> CODEC`  
  _final_
- `BlockState container`
- `BlockType currentBlockType`
- `BlockType interactionState`
- `BlockType interactionState`
- `ItemContainerState itemContainerState`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `int rotationIndex`
- `int rotationIndex`
- `int soundEventIndex`
- `int soundEventIndex`
- `Vector3d soundPos`
- `Vector3d soundPos`
- `Store<EntityStore> store`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `ContainerBlockWindow window`
- `ContainerBlockWindow> windows`

#### Methods / Constructors

- **ctor** `add(pos)`
- **ctor** `add(pos)`
- **ctor** `build()`
- **ctor** `getBlockCenter(rotationIndex, soundPos)`
- **ctor** `getBlockCenter(rotationIndex, soundPos)`
- **ctor** `getBlockForState("CloseWindow")`
- **ctor** `getBlockForState("OpenWindow")`
- **ctor** `getBlockType(pos.x, pos.y, pos.z)`
- **ctor** `getBlockType(pos)`
- **ctor** `getEntity()`
- **ctor** `getInteractionSoundEventIndex()`
- **ctor** `getInteractionSoundEventIndex()`
- **ctor** `getRotationIndex(pos.x, pos.y, pos.z)`
- **ctor** `getRotationIndex(pos.x, pos.y, pos.z)`
- **ctor** `getState(pos.x, pos.y, pos.z, true)`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWindows()`
- **ctor** `if(container instanceof ItemContainerState)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i pos, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `onOpen(ref, world, store)`
- **ctor** `registerCloseEvent(event -> { /* */ windows.remove(uuid, window)`
- **ctor** `remove(uuid, window)`
- **ctor** `setBlockInteractionState(pos, currentBlockType, "CloseWindow")`
- **ctor** `setBlockInteractionState(pos, blockType, "OpenWindow")`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `new Vector3d()`
- **method** `new Vector3d()`

