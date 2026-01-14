# builtin/crafting/state/ProcessingBenchState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/state/ProcessingBenchState.java`

## Types

### class `ProcessingBenchState`

```java
public class ProcessingBenchState extends BenchState implements TickableBlockState, ItemContainerBlockState, DestroyableBlockState, MarkerBlockState, PlacedByBlockState
```

#### Fields

- `boolean active`  
  _private_
- `ListTransaction<ItemStackTransaction> addTransaction`
- `ListTransaction<ItemStackTransaction> addTransaction`
- `boolean allowNoInputProcessing`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder1`
- `ProcessingBench.ProcessingSlot[] benchFuel`
- `BlockType blockType`
- `BlockType blockType`
- `Codec<ProcessingBenchState> CODEC`  
  _final_
- `CombinedItemContainer combinedItemContainer`  
  _private_
- `float craftingTimeReductionModifier`
- `String currentState`
- `double depth`
- `int dropAmount`
- `Vector3d dropPosition`
- `Vector3d dropPosition`
- `float EJECT_SPREAD_VELOCITY`  
  _final_
- `float EJECT_VELOCITY`  
  _final_
- `float EJECT_VERTICAL_VELOCITY`  
  _final_
- `Store<EntityStore> entityStore`
- `Store<EntityStore> entityStore`
- `boolean EXACT_RESOURCE_AMOUNTS`  
  _final_
- `ProcessingBench.ExtraOutput extra`
- `ObjectArrayList<ItemStack> extraItemStacks`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Vector3d frontDir`
- `double frontOffset`
- `ProcessingBench.ProcessingSlot fuel`
- `short fuelCapacity`
- `ItemContainer fuelContainer`  
  _private_
- `String fuelDropItemId`
- `float fuelPercent`
- `double fuelQuality`
- `ProcessingBench.ProcessingSlot fuelSlot`
- `ProcessingBench.ProcessingSlot[] fuelSlots`
- `float fuelTime`  
  _private_
- `boolean hasFuelSlots`
- `BlockBoundingBoxes hitboxAsset`
- `Holder<EntityStore> holder`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `MaterialQuantity ingredient`
- `ProcessingBench.ProcessingSlot[] input`
- `MaterialQuantity[] input`
- `ItemContainer inputContainer`  
  _private_
- `List<MaterialQuantity> inputMaterials`
- `List<MaterialQuantity> inputMaterials`
- `float inputProgress`  
  _private_
- `ProcessingBench.ProcessingSlot inputSlot`
- `short inputSlotsCount`
- `< inputSlotsCount`
- `Item item`
- `String itemId`
- `ItemStack itemInSlot`
- `List<ItemStack> itemStacks`
- `int j`
- `int j`
- `int k`
- `int lastConsumedFuelTotal`  
  _private_
- `BenchTierLevel levelData`
- `ListTransaction<ItemStackTransaction> listTransaction`
- `HytaleLogger LOGGER`  
  _final_
- `WorldMapManager.MarkerReference marker`  
  _protected_
- `MapMarker marker`
- `int matches`
- `MaterialQuantity material`
- `int materialQuantity`
- `MaterialSlotTransaction materialSlotTransaction`
- `BsonDocument metadata`
- `boolean needsUpdate`
- `int nextExtra`  
  _private_
- `ObjectArrayList objectArrayList`
- `ObjectArrayList objectArrayList`
- `ObjectArrayList<ItemStack> objectArrayList`
- `ObjectArrayList<CraftingRecipe> objectArrayList`
- `ObjectArrayList<ItemStack> objectArrayList1`
- `ObjectArrayList<ItemStack> objectArrayList1`
- `ObjectListIterator<MaterialQuantity> objectListIterator`
- `int out`
- `ItemContainer outputContainer`  
  _private_
- `List<ItemStack> outputItemStacks`
- `short outputSlotsCount`
- `Player playerComponent`
- `Vector3i pos`
- `String PROCESS_COMPLETED`  
  _final_
- `String PROCESSING`  
  _final_
- `ProcessingBench processingBench`  
  _private_
- `Set<Short> processingFuelSlots`  
  _final_
- `Set<Short> processingSlots`  
  _final_
- `float progressPercent`
- `float progressPercent`
- `int quantity`
- `ThreadLocalRandom random`
- `CraftingRecipe recipe`  
  _private_
- `CraftingRecipe recipe`
- `String recipeId`  
  _private_
- `List<CraftingRecipe> recipes`
- `List<CraftingRecipe> recipes`
- `float recipeTime`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack remainder`
- `ResourceQuantity resourceQuantity`
- `String resourceTypeId`
- `String resourceTypeId`
- `String resourceTypeId`
- `String resourceTypeId`
- `List<TestRemoveItemSlotResult> result`
- `ObjectArrayList<Holder<EntityStore>> result`
- `RotationTuple rotation`
- `boolean shouldFilterValidIngredients`
- `short slot`
- `ItemStack slot`
- `int slot`
- `IntArrayList slots`
- `IntArrayList slots`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `int success`
- `int tierLevel`
- `ResourceTransaction transaction`
- `ListTransaction<MaterialTransaction> transaction`
- `TransformComponent transformComponent`
- `Transform transformPacket`
- `return true`
- `return true`
- `return true`
- `return true`
- `ObjectArrayList<MaterialQuantity> validIngredients`
- `float velocityX`
- `float velocityZ`
- `ProcessingBenchWindow> windows`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(remainder)`
- **ctor** `add(j)`
- **ctor** `add(remainder)`
- **ctor** `add(remainder)`
- **ctor** `add(0.5D, 0.0D, 0.5D)`
- **ctor** `add(0.5D, 0.0D, 0.5D)`
- **ctor** `add(frontDir.x * frontOffset, 0.0D, frontDir.z * frontOffset)`
- **ctor** `add(holder)`
- **ctor** `add(0.5D, 0.0D, 0.5D)`
- **ctor** `add(j)`
- **ctor** `add(craftingRecipe)`
- **ctor** `addAll(inputMaterials)`
- **ctor** `addEntities(arrayOfHolder, AddReason.SPAWN)`
- **ctor** `addEntities(arrayOfHolder1, AddReason.SPAWN)`
- **ctor** `addEntities(arrayOfHolder, AddReason.SPAWN)`
- **ctor** `addItemStacks(outputItemStacks, false, false, false)`
- **ctor** `addItemStacks(outputItemStacks, false, false, false)`
- **ctor** `build()`
- **ctor** `ceil(this.fuelTime)`
- **ctor** `checkForRecipeUpdate()`
- **method** `void checkForRecipeUpdate()`  
  _private_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearRecipe()`
- **ctor** `clearRecipe()`
- **method** `void clearRecipe()`  
  _private_
- **ctor** `closeAndRemoveAll(this.windows)`
- **method** `new CombinedItemContainer(new ItemContainer[] { this.fuelContainer, this.inputContainer, this.outputContainer })`
- **ctor** `current()`
- **ctor** `depth()`
- **ctor** `dropAllItemStacks()`
- **ctor** `dropFuelItems(itemStacks)`
- **method** `void dropFuelItems(@Nonnull List<ItemStack> itemStacks)`  
  _public_
- **method** `Holder<EntityStore>[] ejectItems(@Nonnull ComponentAccessor<EntityStore> accessor, @Nonnull List<ItemStack> itemStacks)`  
  _private_
- **ctor** `emptyArray()`
- **ctor** `for(CraftingRecipe recipe : recipes)`
- **ctor** `for(int i = 0; i < benchFuel.length; i++)`
- **ctor** `for(TestRemoveItemSlotResult item : result)`
- **ctor** `for(int i = 0; i < fuelSlots.length; i++)`
- **ctor** `for(int i = 0; i < fuelSlots.length; i++)`
- **ctor** `for(int j = 0; j < this.inputContainer.getCapacity()`
- **ctor** `for(MaterialQuantity material : inputMaterials)`
- **ctor** `for(int i = 0; i < slots.size()`
- **ctor** `for(ItemStack item : itemStacks)`
- **ctor** `for(CraftingRecipe craftingRecipe : recipes)`
- **ctor** `for(int j = 0; j < this.inputContainer.getCapacity()`
- **ctor** `for(MaterialQuantity craftingMaterial : input)`
- **ctor** `for(int k = 0; k < slots.size()`
- **ctor** `for(CraftingRecipe rec : objectArrayList)`
- **ctor** `forEnclosingClass()`
- **ctor** `generateItemDrop(accessor, item, dropPosition, Vector3f.ZERO, velocityX, 3.25F, velocityZ)`
- **ctor** `getAsset(fuelDropItemId)`
- **ctor** `getBlockPosition()`
- **ctor** `getBlockType()`
- **ctor** `getBlockType()`
- **ctor** `getCenteredBlockPosition()`
- **ctor** `getCraftingTimeReductionModifier()`
- **method** `float getCraftingTimeReductionModifier()`  
  _private_
- **ctor** `getCurrentInteractionState(blockType)`
- **ctor** `getExtraOutput()`
- **ctor** `getFirst()`
- **ctor** `getFuel()`
- **ctor** `getFuel()`
- **ctor** `getFuelDropItemId()`
- **ctor** `getFuelQuality()`
- **ctor** `getId()`
- **ctor** `getInput(tierLevel)`
- **ctor** `getInput()`
- **ctor** `getInputMaterials(recipe)`
- **ctor** `getInputMaterials(this.recipe)`
- **method** `float getInputProgress()`  
  _public_
- **ctor** `getInt(i)`
- **ctor** `getInt(k)`
- **method** `CombinedItemContainer getItemContainer()`  
  _public_
- **ctor** `getItemId()`
- **ctor** `getMetadata()`
- **ctor** `getOutputItemStacks(this.recipe)`
- **ctor** `getOutputSlotsCount(tierLevel)`
- **ctor** `getPerFuelItemsConsumed()`
- **ctor** `getQuantity()`
- **method** `CraftingRecipe getRecipe()`  
  _public_
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `getResourceTypeId()`
- **ctor** `getResourceTypeId()`
- **ctor** `getResourceTypeId()`
- **ctor** `getSlotMaterialsToRemove(inputMaterials, true, true)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getTierLevel()`
- **ctor** `getTimeSeconds()`
- **method** `ProcessingBenchWindow> getWindows()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(this.bench == null)`
- **ctor** `if(arrayOfHolder.length > 0)`
- **ctor** `if(this.nextExtra == -1)`
- **ctor** `if(resourceTypeId != null)`
- **method** `else if(shouldFilterValidIngredients)`
- **ctor** `if(itemStack == null)`
- **ctor** `if(fuelCapacity > 0)`
- **ctor** `if(resourceTypeId != null)`
- **ctor** `if(arrayOfHolder.length > 0)`
- **ctor** `if(this.recipe != null)`
- **ctor** `if(!allowNoInputProcessing)`
- **ctor** `if(this.fuelTime > 0.0F && this.active)`
- **ctor** `if(this.fuelTime > 0.0F)`
- **ctor** `if(itemInSlot != null)`
- **ctor** `if(slot != null)`
- **ctor** `if(this.nextExtra <= 0)`
- **ctor** `if(needsUpdate)`
- **ctor** `if(this.recipe != null)`
- **ctor** `if(craftingTimeReductionModifier > 0.0F)`
- **ctor** `if(this.inputProgress > recipeTime)`
- **ctor** `if(recipeTime > 0.0F)`
- **ctor** `if(inputMaterials != null)`
- **method** `else if(this.recipe != null && recipeTime > 0.0F)`
- **ctor** `if(blockType == null)`
- **ctor** `if(hitboxAsset == null)`
- **ctor** `if(holder != null)`
- **ctor** `if(this.active != active)`
- **ctor** `if(!active)`
- **ctor** `if(this.fuelTime > this.lastConsumedFuelTotal)`
- **ctor** `if(this.combinedItemContainer != null)`
- **ctor** `if(arrayOfHolder.length > 0)`
- **ctor** `if(this.recipe == null && this.recipeId != null)`
- **ctor** `if(out == 0)`
- **ctor** `if(matches == input.length)`
- **ctor** `if(fuelDropItemId != null)`
- **method** `boolean initialize(@Nonnull BlockType blockType)`  
  _public_
- **method** `new IntArrayList()`
- **method** `new IntArrayList()`
- **method** `boolean isActive()`  
  _public_
- **ctor** `iterator()`
- **ctor** `log("Do Process for %s %s", this.recipeId, this.recipe)`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **method** `new MaterialQuantity(itemId, resourceTypeId, null, materialQuantity, metadata)`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void onDestroy()`  
  _public_
- **ctor** `onDestroy()`
- **method** `void onItemChange(ItemContainer.ItemContainerChangeEvent event)`  
  _public_
- **method** `void onTierLevelChange()`  
  _protected_
- **ctor** `onTierLevelChange()`
- **method** `void placedBy(@Nonnull Ref<EntityStore> playerRef, @Nonnull String blockTypeKey, @Nonnull BlockState blockState, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void playSound(@Nonnull World world, int soundEventIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **ctor** `playSoundEvent3d(soundEventIndex, SoundCategory.SFX, pos.x + 0.5D, pos.y + 0.5D, pos.z + 0.5D, componentAccessor)`
- **ctor** `registerChangeEvent(EventPriority.LAST, this::onItemChange)`
- **ctor** `registerChangeEvent(EventPriority.LAST, this::onItemChange)`
- **ctor** `registerChangeEvent(EventPriority.LAST, this::onItemChange)`
- **ctor** `remove()`
- **ctor** `removeInt(i)`
- **ctor** `removeInt(k)`
- **ctor** `removeMaterials(inputMaterials, true, true, true)`
- **ctor** `removeResource(resourceQuantity, true, true, true)`
- **method** `new ResourceQuantity(resourceTypeId, 1)`
- **ctor** `rotateY(frontDir, frontDir)`
- **method** `void sendProcessingFuelSlots()`  
  _private_
- **ctor** `sendProcessingFuelSlots()`
- **ctor** `sendProcessingSlots()`
- **method** `void sendProcessingSlots()`  
  _private_
- **ctor** `sendProcessingSlots()`
- **ctor** `sendProgress(0.0F)`
- **ctor** `sendProgress(0.0F)`
- **ctor** `sendProgress(progressPercent)`
- **ctor** `sendProgress(0.0F)`
- **ctor** `sendProgress(progressPercent)`
- **ctor** `sendProgress(0.0F)`
- **method** `void sendProgress(float progress)`  
  _private_
- **ctor** `sendProgress(0.0F)`
- **ctor** `sendProgress(0.0F)`
- **ctor** `setActive(true)`
- **ctor** `setActive(false)`
- **ctor** `setActive(false)`
- **ctor** `setActive(false)`
- **ctor** `setActive(false)`
- **ctor** `setActive(false)`
- **ctor** `setActive(false)`
- **method** `boolean setActive(boolean active)`  
  _public_
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("Processing", blockType)`
- **ctor** `setBlockInteractionState("ProcessCompleted", blockType)`
- **ctor** `setBlockInteractionState("default", blockType)`
- **ctor** `setBlockInteractionState("ProcessCompleted", blockType)`
- **method** `void setBlockInteractionState(@Nonnull String state, @Nonnull BlockType blockType)`  
  _public_
- **ctor** `setFuelTime(fuelPercent)`
- **ctor** `setGlobalFilter(FilterType.ALLOW_OUTPUT_ONLY)`
- **method** `void setMarker(WorldMapManager.MarkerReference marker)`  
  _public_
- **ctor** `setMaxFuel(this.lastConsumedFuelTotal)`
- **ctor** `setProcessingFuelSlots(this.processingFuelSlots)`
- **ctor** `setupSlots()`
- **method** `void setupSlots()`  
  _private_
- **ctor** `setupSlots()`
- **ctor** `shouldAllowNoInputProcessing()`
- **ctor** `shouldFilterValidIngredients()`
- **method** `void tick(float dt, int index, ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `toArray(x$0 -> new Holder[x$0])`
- **ctor** `updateFuelValues()`
- **method** `void updateFuelValues()`  
  _public_
- **ctor** `updateRecipe()`
- **ctor** `updateRecipe()`
- **method** `void updateRecipe()`  
  _private_
- **method** `new Vector3d(0.0D, 0.0D, 1.0D)`
- **ctor** `while(dropAmount > 0)`

