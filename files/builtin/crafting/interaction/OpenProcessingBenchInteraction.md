# builtin/crafting/interaction/OpenProcessingBenchInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/interaction/OpenProcessingBenchInteraction.java`

## Types

### class `OpenProcessingBenchInteraction`

```java
public class OpenProcessingBenchInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `ProcessingBenchState benchState`
- `BlockType blockType`
- `Bench blockTypeBench`
- `BuilderCodec<OpenProcessingBenchInteraction> CODEC`  
  _final_
- `BlockType currentBlockType`
- `String interactionState`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `int soundEventIndex`
- `int soundEventIndex`
- `BlockState state`
- `Store<EntityStore> store`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `ProcessingBenchWindow window`
- `ProcessingBenchWindow> windows`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBench()`
- **ctor** `getBlockType(pos.x, pos.y, pos.z)`
- **ctor** `getBlockType(pos)`
- **ctor** `getCurrentInteractionState(currentBlockType)`
- **ctor** `getEntity()`
- **ctor** `getLocalCloseSoundEventIndex()`
- **ctor** `getLocalOpenSoundEventIndex()`
- **ctor** `getState(pos.x, pos.y, pos.z, true)`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWindows()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(state instanceof ProcessingBenchState)`
- **ctor** `if(soundEventIndex == 0)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i pos, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `new ProcessingBenchWindow(benchState)`
- **ctor** `registerCloseEvent(event -> { /* */ windows.remove(uuid, window)`
- **ctor** `remove(uuid, window)`
- **ctor** `setBlockInteractionState(pos, currentBlockType, "default")`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **ctor** `updateFuelValues()`

