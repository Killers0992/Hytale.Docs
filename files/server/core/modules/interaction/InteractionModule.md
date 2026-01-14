# server/core/modules/interaction/InteractionModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/InteractionModule.java`

## Types

### class `InteractionModule`

```java
public class InteractionModule extends JavaPlugin
```

#### Fields

- `byte activeHotbarSlot`
- `BlockCounter> blockCounterResourceType`
- `BlockPosition blockPositionPacket`
- `CameraManager cameraManagerComponent`
- `ChainingInteraction.Data> chainingDataComponent`
- `PlayerMouseButtonEvent> dispatcher`
- `PlayerMouseMotionEvent> dispatcher`
- `EntityStore entityComponentStore`
- `Ref<EntityStore> entityReference`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `EventRegistry eventRegistry`
- `InteractionModule instance`  
  _static_
- `return instance`
- `EnumCodec<InteractionType> INTERACTION_TYPE_CODEC`  
  _final_
- `EnumSet<InteractionType>> INTERACTION_TYPE_SET_CODEC`
- `InteractionManager> interactionManagerComponent`
- `Interactions> interactionsComponentType`
- `Inventory inventory`
- `Item item`
- `ItemStack itemInHand`
- `ItemStack itemInOffHand`
- `PluginManifest MANIFEST`  
  _final_
- `MouseButtonType mouseButtonType`
- `PlacedByInteractionComponent> placedByComponentType`
- `Item primaryItem`
- `Item secondaryItem`
- `Vector3i targetBlock`
- `Entity targetEntity`
- `TrackedPlacement> trackedPlacementComponentType`
- `WorldInteraction worldInteraction_`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `dispatchFor(PlayerMouseButtonEvent.class)`
- **ctor** `dispatchFor(PlayerMouseMotionEvent.class)`
- **method** `void doMouseInteraction(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull MouseInteraction packet, @Nonnull Player playerComponent, @Nonnull PlayerRef playerRefComponent)`  
  _public_
- **method** `new EnumCodec(InteractionType.class)`
- **method** `InteractionModule get()`  
  _static_
- **ctor** `getActiveHotbarSlot()`
- **method** `BlockCounter> getBlockCounterResourceType()`
- **method** `ChainingInteraction.Data> getChainingDataComponent()`
- **ctor** `getEntity(entityReference, componentAccessor)`
- **ctor** `getEntityStoreRegistry()`
- **ctor** `getEventRegistry()`
- **ctor** `getExternalData()`
- **method** `InteractionManager> getInteractionManagerComponent()`
- **method** `Interactions> getInteractionsComponentType()`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getItem()`
- **ctor** `getItemInHand()`
- **method** `PlacedByInteractionComponent> getPlacedByComponentType()`
- **ctor** `getRefFromNetworkId(worldInteraction_.entityId)`
- **method** `TrackedPlacement> getTrackedPlacementComponentType()`
- **ctor** `getUtilityItem()`
- **method** `void handledLoadedInteractions(@Nonnull LoadedAssetsEvent<String, Interaction, ?> event)`  
  _static_
- **method** `void handledLoadedRootInteractions(@Nonnull LoadedAssetsEvent<String, RootInteraction, ?> event)`  
  _static_
- **method** `void handledRemovedInteractions(@Nonnull RemovedAssetsEvent<String, Interaction, ?> event)`  
  _static_
- **ctor** `handleMouseButtonState(packet.mouseButton.mouseButtonType, packet.mouseButton.state, targetBlock)`
- **ctor** `if(activeHotbarSlot != packet.activeSlot)`
- **ctor** `if(mouseButtonType == MouseButtonType.Left)`
- **method** `else if(mouseButtonType == MouseButtonType.Right && secondaryItem != null)`
- **ctor** `if(worldInteraction_.entityId < 0)`
- **ctor** `if(packet.mouseButton != null)`
- **method** `public InteractionModule(@Nonnull JavaPluginInit init)`
- **ctor** `register("Simple", SimpleInteraction.class, SimpleInteraction.CODEC)`
- **ctor** `register("PlaceBlock", PlaceBlockInteraction.class, PlaceBlockInteraction.CODEC)`
- **ctor** `register("PlaceFluid", PlaceFluidInteraction.class, PlaceFluidInteraction.CODEC)`
- **ctor** `register("BreakBlock", BreakBlockInteraction.class, BreakBlockInteraction.CODEC)`
- **ctor** `register("PickBlock", PickBlockInteraction.class, PickBlockInteraction.CODEC)`
- **ctor** `register("UseBlock", UseBlockInteraction.class, UseBlockInteraction.CODEC)`
- **ctor** `register("BlockCondition", BlockConditionInteraction.class, BlockConditionInteraction.CODEC)`
- **ctor** `register("ChangeBlock", ChangeBlockInteraction.class, ChangeBlockInteraction.CODEC)`
- **ctor** `register("ChangeState", ChangeStateInteraction.class, ChangeStateInteraction.CODEC)`
- **ctor** `register("UseEntity", UseEntityInteraction.class, UseEntityInteraction.CODEC)`
- **ctor** `register("BuilderTool", BuilderToolInteraction.class, BuilderToolInteraction.CODEC)`
- **ctor** `register("ModifyInventory", ModifyInventoryInteraction.class, ModifyInventoryInteraction.CODEC)`
- **ctor** `register("Charging", ChargingInteraction.class, ChargingInteraction.CODEC)`
- **ctor** `register("DestroyBlock", DestroyBlockInteraction.class, DestroyBlockInteraction.CODEC)`
- **ctor** `register("CycleBlockGroup", CycleBlockGroupInteraction.class, CycleBlockGroupInteraction.CODEC)`
- **ctor** `register("Explode", ExplodeInteraction.class, ExplodeInteraction.CODEC)`
- **ctor** `register("Chaining", ChainingInteraction.class, ChainingInteraction.CODEC)`
- **ctor** `register("ChainFlag", ChainFlagInteraction.class, ChainFlagInteraction.CODEC)`
- **ctor** `register("CancelChain", CancelChainInteraction.class, CancelChainInteraction.CODEC)`
- **ctor** `register("Condition", ConditionInteraction.class, ConditionInteraction.CODEC)`
- **ctor** `register("FirstClick", FirstClickInteraction.class, FirstClickInteraction.CODEC)`
- **ctor** `register("Repeat", RepeatInteraction.class, RepeatInteraction.CODEC)`
- **ctor** `register("Parallel", ParallelInteraction.class, ParallelInteraction.CODEC)`
- **ctor** `register("Serial", SerialInteraction.class, SerialInteraction.CODEC)`
- **ctor** `register("ChangeActiveSlot", ChangeActiveSlotInteraction.class, ChangeActiveSlotInteraction.CODEC)`
- **ctor** `register("Selector", SelectInteraction.class, SelectInteraction.CODEC)`
- **ctor** `register("DamageEntity", DamageEntityInteraction.class, DamageEntityInteraction.CODEC)`
- **ctor** `register("LaunchProjectile", LaunchProjectileInteraction.class, LaunchProjectileInteraction.CODEC)`
- **ctor** `register("Wielding", WieldingInteraction.class, WieldingInteraction.CODEC)`
- **ctor** `register("Replace", ReplaceInteraction.class, ReplaceInteraction.CODEC)`
- **ctor** `register("StatsCondition", StatsConditionInteraction.class, StatsConditionInteraction.CODEC)`
- **ctor** `register("StatsConditionWithModifier", StatsConditionWithModifierInteraction.class, StatsConditionWithModifierInteraction.CODEC)`
- **ctor** `register("SpawnPrefab", SpawnPrefabInteraction.class, SpawnPrefabInteraction.CODEC)`
- **ctor** `register("SendMessage", SendMessageInteraction.class, SendMessageInteraction.CODEC)`
- **ctor** `register("EquipItem", EquipItemInteraction.class, EquipItemInteraction.CODEC)`
- **ctor** `register("RefillContainer", RefillContainerInteraction.class, RefillContainerInteraction.CODEC)`
- **ctor** `register("Door", DoorInteraction.class, DoorInteraction.CODEC)`
- **ctor** `register("IncreaseBackpackCapacity", IncreaseBackpackCapacityInteraction.class, IncreaseBackpackCapacityInteraction.CODEC)`
- **ctor** `register("CheckUniqueItemUsage", CheckUniqueItemUsageInteraction.class, CheckUniqueItemUsageInteraction.CODEC)`
- **ctor** `register("LaunchPad", LaunchPadInteraction.class, LaunchPadInteraction.CODEC)`
- **ctor** `register("OpenContainer", OpenContainerInteraction.class, OpenContainerInteraction.CODEC)`
- **ctor** `register("OpenItemStackContainer", OpenItemStackContainerInteraction.class, OpenItemStackContainerInteraction.CODEC)`
- **ctor** `register("DestroyCondition", DestroyConditionInteraction.class, DestroyConditionInteraction.CODEC)`
- **ctor** `register("OpenCustomUI", OpenCustomUIInteraction.class, OpenCustomUIInteraction.CODEC)`
- **ctor** `register("OpenPage", OpenPageInteraction.class, OpenPageInteraction.CODEC)`
- **ctor** `register("ApplyEffect", ApplyEffectInteraction.class, ApplyEffectInteraction.CODEC)`
- **ctor** `register("ClearEntityEffect", ClearEntityEffectInteraction.class, ClearEntityEffectInteraction.CODEC)`
- **ctor** `register("RemoveEntity", RemoveEntityInteraction.class, RemoveEntityInteraction.CODEC)`
- **ctor** `register("EffectCondition", EffectConditionInteraction.class, EffectConditionInteraction.CODEC)`
- **ctor** `register("ApplyForce", ApplyForceInteraction.class, ApplyForceInteraction.CODEC)`
- **ctor** `register("ChangeStat", ChangeStatInteraction.class, ChangeStatInteraction.CODEC)`
- **ctor** `register("ChangeStatWithModifier", ChangeStatWithModifierInteraction.class, ChangeStatWithModifierInteraction.CODEC)`
- **ctor** `register("MovementCondition", MovementConditionInteraction.class, MovementConditionInteraction.CODEC)`
- **ctor** `register("ResetCooldown", ResetCooldownInteraction.class, ResetCooldownInteraction.CODEC)`
- **ctor** `register("TriggerCooldown", TriggerCooldownInteraction.class, TriggerCooldownInteraction.CODEC)`
- **ctor** `register("CooldownCondition", CooldownConditionInteraction.class, CooldownConditionInteraction.CODEC)`
- **ctor** `register("IncrementCooldown", IncrementCooldownInteraction.class, IncrementCooldownInteraction.CODEC)`
- **ctor** `register("AddItem", AddItemInteraction.class, AddItemInteraction.CODEC)`
- **ctor** `register("Interrupt", InterruptInteraction.class, InterruptInteraction.CODEC)`
- **ctor** `register("RunRootInteraction", RunRootInteraction.class, RunRootInteraction.CODEC)`
- **ctor** `register("Camera", CameraInteraction.class, CameraInteraction.CODEC)`
- **ctor** `register("ToggleGlider", ToggleGliderInteraction.class, ToggleGliderInteraction.CODEC)`
- **ctor** `register(LoadedAssetsEvent.class, RootInteraction.class, InteractionModule::handledLoadedRootInteractions)`
- **ctor** `register(LoadedAssetsEvent.class, Interaction.class, InteractionModule::handledLoadedInteractions)`
- **ctor** `register(RemovedAssetsEvent.class, Interaction.class, InteractionModule::handledRemovedInteractions)`
- **ctor** `register("PlacementCountCondition", PlacementCountConditionInteraction.class, PlacementCountConditionInteraction.CODEC)`
- **ctor** `registerComponent(Interactions.class, "Interactions", Interactions.CODEC)`
- **ctor** `registerComponent(PlacedByInteractionComponent.class, "PlacedByInteraction", PlacedByInteractionComponent.CODEC)`
- **ctor** `registerComponent(ChainingInteraction.Data.class, com.hypixel.hytale.server.core.modules.interaction.interaction.config.client.ChainingInteraction.Data::new)`
- **ctor** `registerComponent(TrackedPlacement.class, "TrackedPlacement", TrackedPlacement.CODEC)`
- **ctor** `registerResource(BlockCounter.class, "BlockCounter", BlockCounter.CODEC)`
- **ctor** `setLastBlockPosition(targetBlock)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `new UnsupportedOperationException()`
- **method** `new Vector3i(blockPositionPacket.x, blockPositionPacket.y, blockPositionPacket.z)`

