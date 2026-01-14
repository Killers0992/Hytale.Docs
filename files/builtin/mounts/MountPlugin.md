# builtin/mounts/MountPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountPlugin.java`

## Types

### class `MountPlugin`

```java
public class MountPlugin extends JavaPlugin
```

#### Fields

- `BlockMountComponent> blockMountComponentType`
- `Ref<EntityStore> entityReference`
- `return instance`
- `MountPlugin instance`  
  _static_
- `MinecartComponent> minecartComponentType`
- `NPCMountComponent mountComponent`
- `NPCMountComponent> mountComponentType`
- `MountedByComponent> mountedByComponentType`
- `MountedComponent> mountedComponentType`
- `int mountEntityId`
- `MovementManager movementManagerComponent`
- `NPCEntity npcComponent`
- `PlayerRef ownerPlayerRef`
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> reference`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **method** `void checkDismountNpc(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Player playerComponent)`  
  _static_
- **ctor** `dismountNpc(store, mountEntityId)`
- **method** `void dismountNpc(@Nonnull ComponentAccessor<EntityStore> store, int mountEntityId)`  
  _static_
- **method** `BlockMountComponent> getBlockMountComponentType()`
- **method** `MountPlugin getInstance()`  
  _static_
- **method** `MinecartComponent> getMinecartComponentType()`
- **method** `NPCMountComponent> getMountComponentType()`
- **method** `MountedByComponent> getMountedByComponentType()`
- **method** `MountedComponent> getMountedComponentType()`
- **ctor** `getMountEntityId()`
- **ctor** `getOwnerPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRefFromNetworkId(mountEntityId)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(ownerPlayerRef != null)`
- **method** `public MountPlugin(@Nonnull JavaPluginInit init)`
- **method** `void onPlayerDisconnect(@Nonnull PlayerDisconnectEvent event)`  
  _static_
- **ctor** `register(PlayerDisconnectEvent.class, MountPlugin::onPlayerDisconnect)`
- **ctor** `register("SpawnMinecart", SpawnMinecartInteraction.class, SpawnMinecartInteraction.CODEC)`
- **ctor** `register("Mount", MountInteraction.class, MountInteraction.CODEC)`
- **ctor** `register("Seating", SeatingInteraction.class, SeatingInteraction.CODEC)`
- **ctor** `registerComponent(BlockMountComponent.class, BlockMountComponent::new)`
- **ctor** `registerComponent(NPCMountComponent.class, "Mount", NPCMountComponent.CODEC)`
- **ctor** `registerComponent(MountedByComponent.class, MountedByComponent::new)`
- **ctor** `registerComponent(MinecartComponent.class, "Minecart", MinecartComponent.CODEC)`
- **ctor** `registerCoreComponentType("Mount", com.hypixel.hytale.builtin.mounts.npc.builders.BuilderActionMount::new)`
- **ctor** `registerSubPacketHandlers(MountGamePacketHandler::new)`
- **ctor** `resetDefaultsAndUpdate(reference, store)`
- **ctor** `resetOriginalMountRole(entityReference, store, mountComponent)`
- **method** `void resetOriginalMountRole(@Nonnull Ref<EntityStore> entityReference, @Nonnull ComponentAccessor<EntityStore> store, @Nonnull NPCMountComponent mountComponent)`  
  _static_
- **ctor** `resetOriginalPlayerMovementSettings(ownerPlayerRef, store)`
- **method** `void resetOriginalPlayerMovementSettings(@Nonnull PlayerRef playerRef, @Nonnull ComponentAccessor<EntityStore> store)`  
  _static_
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `new UnsupportedOperationException("Mounted component cannot be default constructed")`

