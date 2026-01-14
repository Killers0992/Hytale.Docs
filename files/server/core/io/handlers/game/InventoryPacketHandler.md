# server/core/io/handlers/game/InventoryPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/game/InventoryPacketHandler.java`

## Types

### class `InventoryPacketHandler`

```java
public class InventoryPacketHandler implements SubPacketHandler
```

#### Fields

- `CombinedItemContainer combinedInventory`
- `int currentIndex`
- `byte currentSlot`
- `int desiredIndex`
- `Item desiredItem`
- `String dragSound`
- `int dragSoundIndex`
- `DropItemEvent.PlayerRequest event`
- `SwitchActiveSlotEvent event`
- `SwitchActiveSlotEvent event`
- `ItemStack existing`
- `ItemStack fStack`
- `ItemContainer hotbar`
- `short i`
- `Inventory inventory`
- `Inventory inventory`
- `Inventory inventory`
- `Inventory inventory`
- `Inventory inventory`
- `Inventory inventory`
- `Inventory inventory`
- `Inventory inventory`
- `int inventorySectionId`
- `Item item`
- `Item item`
- `Item item`
- `ItemStack item`
- `ItemArmor itemArmor`
- `ItemContainerWindow itemContainerWindow`
- `String itemId`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack maxSelectorTool`
- `short maxSlot`
- `byte newSlot`
- `IPacketHandler packetHandler`  
  _final_
- `PacketHandler packetHandler`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `ItemStack potentialSelector`
- `byte previousSlot`
- `int quantity`
- `int quantity`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `ItemStack remainder`
- `ItemStack remainder`
- `ItemStack replacement`
- `ItemContainer sectionById`
- `BlockSelectorToolData selectorTool`
- `BlockGroup set`
- `byte slot`
- `List<ItemStackSlotTransaction> slotTransactions`
- `SortType sortType`
- `ItemSoundSet soundSet`
- `ItemStack stack`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `byte targetSlot`
- `BlockSelectorToolData toolData`
- `ItemStackTransaction transaction`
- `ItemStackTransaction transaction`
- `ItemStackSlotTransaction transaction`
- `Window window`
- `Window window1`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `addItemStack(itemStack)`
- **ctor** `addItemStack(itemStack)`
- **ctor** `addItemStack(itemStack)`
- **ctor** `disconnect("Attempted to change the hotbar slot without an interaction")`
- **ctor** `disconnect("Attempted to set " + packet.inventorySectionId + " slot outside of range!")`
- **ctor** `disconnect("Attempted to set hotbar slot to already selected hotbar slot!")`
- **ctor** `for(i = 0; i < combinedInventory.getCapacity()`
- **ctor** `for(ItemStackSlotTransaction slotTransaction : slotTransactions)`
- **ctor** `fromPacket(packet.item)`
- **ctor** `fromPacket(packet.item)`
- **ctor** `fromPacket(packet.item)`
- **ctor** `get(ItemSoundEvent.Drop)`
- **ctor** `getActiveHotbarSlot()`
- **ctor** `getActiveSlot(inventorySectionId)`
- **ctor** `getActiveSlot(packet.inventorySectionId)`
- **ctor** `getArmor()`
- **ctor** `getAsset(packet.itemId)`
- **ctor** `getBlockSelectorToolData()`
- **ctor** `getBlockSelectorToolData()`
- **ctor** `getCombinedArmorHotbarUtilityStorage()`
- **ctor** `getHotbar()`
- **ctor** `getIndex(desiredItem)`
- **ctor** `getIndex(dragSound)`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getItemId()`
- **ctor** `getItemStack(i)`
- **ctor** `getNewSlot()`
- **ctor** `getNewSlot()`
- **ctor** `getOutput()`
- **ctor** `getPacketHandler()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getQuantity()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `getSectionById(packet.inventorySectionId)`
- **ctor** `getSlotTransactions()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWindow(packet.inventorySectionId)`
- **ctor** `getWindow(packet.inventorySectionId)`
- **ctor** `getWindow(packet.inventorySectionId)`
- **ctor** `getWindow(packet.inventorySectionId)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **method** `void handle(@Nonnull SetCreativeItem packet)`  
  _public_
- **method** `void handle(@Nonnull DropCreativeItem packet)`  
  _public_
- **method** `void handle(SwitchHotbarBlockSet packet)`  
  _public_
- **method** `void handle(@Nonnull SmartGiveCreativeItem packet)`  
  _public_
- **method** `void handle(@Nonnull DropItemStack packet)`  
  _public_
- **method** `void handle(@Nonnull MoveItemStack packet)`  
  _public_
- **method** `void handle(@Nonnull SmartMoveItemStack packet)`  
  _public_
- **method** `void handle(@Nonnull SetActiveSlot packet)`  
  _public_
- **method** `void handle(@Nonnull InventoryAction packet)`  
  _public_
- **ctor** `if(quantity > 0)`
- **ctor** `if(packet.slotId < 0)`
- **ctor** `if(packet.override)`
- **method** `else if(packet.override)`
- **ctor** `if(slot == -1)`
- **ctor** `if(set == null)`
- **ctor** `if(desiredItem == null)`
- **ctor** `if(currentIndex == -1)`
- **ctor** `if(desiredIndex == -1 || desiredIndex == currentIndex)`
- **ctor** `if(selectorTool != null)`
- **ctor** `if(maxSelectorTool == null)`
- **ctor** `if(soundSet == null)`
- **ctor** `if(dragSound == null)`
- **ctor** `if(dragSoundIndex == 0)`
- **ctor** `if(itemArmor != null)`
- **ctor** `if(packet.toSectionId != packet.fromSectionId && packet.toSectionId == -5)`
- **ctor** `if(currentSlot == newSlot)`
- **ctor** `if(packet.inventorySectionId == -1)`
- **ctor** `if(targetSlot != packet.activeSlot)`
- **ctor** `if(targetSlot != previousSlot)`
- **ctor** `if(packet.inventorySectionId < 0 && packet.inventorySectionId != -9)`
- **ctor** `if(packet.inventorySectionId == -9)`
- **ctor** `if(packet.inventorySectionId == -9)`
- **ctor** `if(packet.inventorySectionId == -9)`
- **ctor** `if(packet.inventorySectionId == 0)`
- **ctor** `if(window1 instanceof ItemContainerWindow)`
- **method** `public InventoryPacketHandler(IPacketHandler packetHandler)`
- **ctor** `moveItem(packet.fromSectionId, packet.fromSlotId, packet.quantity, packet.toSectionId, packet.toSlotId)`
- **ctor** `putAll(packet.inventorySectionId)`
- **ctor** `putAll(packet.inventorySectionId)`
- **ctor** `quickStack(packet.inventorySectionId)`
- **ctor** `quickStack(packet.inventorySectionId)`
- **method** `void registerHandlers()`  
  _public_
- **ctor** `sendInventory()`
- **ctor** `setActiveSlot(inventorySectionId, newSlot)`
- **ctor** `setActiveSlot(packet.inventorySectionId, targetSlot)`
- **ctor** `smartMoveItem(packet.fromSectionId, packet.fromSlotId, packet.quantity, packet.moveType)`
- **ctor** `sortItems(sortType)`
- **ctor** `sortItems(sortType)`
- **ctor** `sortStorage(sortType)`
- **ctor** `switch(packet.moveType)`
- **ctor** `switch(packet.inventoryActionType)`
- **method** `new SwitchActiveSlotEvent(inventorySectionId, currentSlot, newSlot, true)`
- **method** `new SwitchActiveSlotEvent(packet.inventorySectionId, previousSlot, targetSlot, false)`
- **ctor** `takeAll(packet.inventorySectionId)`
- **ctor** `takeAll(packet.inventorySectionId)`

