# builtin/mounts/interactions/SeatingInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/interactions/SeatingInteraction.java`

## Types

### class `SeatingInteraction`

```java
public class SeatingInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BuilderCodec<SeatingInteraction> CODEC`  
  _final_
- `BlockMountAPI.Mounted mounted`
- `Player player`
- `BlockPosition rawTarget`
- `Ref<EntityStore> ref`
- `BlockMountAPI.BlockMountResult result`
- `String seatSoundId`
- `int soundEventIndex`
- `int soundEventIndex`
- `BlockSoundSet soundSet`
- `Vector3f whereWasHit`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getEntity()`
- **ctor** `getIndex("Creative_Play_Add_Mask")`
- **ctor** `getIndex(seatSoundId)`
- **ctor** `getMetaObject(TARGET_BLOCK_RAW)`
- **ctor** `getOrDefault(BlockSoundEvent.Walk, null)`
- **method** `else if(result instanceof BlockMountAPI.Mounted)`
- **ctor** `if(seatSoundId != null)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `mountOnBlock(ref, commandBuffer, targetBlock, whereWasHit)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `new Vector3f(rawTarget.x + 0.5F, rawTarget.y + 0.5F, rawTarget.z + 0.5F)`

