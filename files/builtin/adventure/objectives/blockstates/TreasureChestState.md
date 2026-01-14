# builtin/adventure/objectives/blockstates/TreasureChestState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/blockstates/TreasureChestState.java`

## Types

### class `TreasureChestState`

```java
public class TreasureChestState extends ItemContainerState /* */ implements BreakValidatedBlockState /* */ implements BreakValidatedBlockState /* */
```

#### Fields

- `UUID chestUUID`  
  _protected_
- `BuilderCodec<TreasureChestState> CODEC`  
  _final_
- `TreasureChestOpeningEvent> dispatcher`
- `Objective objective`
- `UUID objectiveUUID`  
  _protected_
- `boolean opened`  
  _protected_
- `return true`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `addItemStacks(itemStacks)`
- **ctor** `build()`
- **method** `boolean canDestroy(@Nonnull Ref<EntityStore> playerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean canOpen(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getObjective(this.objectiveUUID)`
- **ctor** `if(!this.opened)`
- **method** `void onOpen(@Nonnull Ref<EntityStore> ref, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void setObjectiveData(UUID objectiveUUID, UUID chestUUID, List<ItemStack> itemStacks)`  
  _public_
- **ctor** `setOpened(true)`
- **method** `void setOpened(boolean opened)`  
  _public_

