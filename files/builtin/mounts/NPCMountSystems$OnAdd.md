# builtin/mounts/NPCMountSystems$OnAdd.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/NPCMountSystems$OnAdd.java`

## Types

### class `OnAdd`

```java
public class OnAdd extends RefSystem<EntityStore> /* */
```

#### Fields

- `NPCMountComponent mountComponent`
- `NPCMountComponent> mountComponentType`
- `int networkId`
- `NetworkId networkIdComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `MountNPC packet`
- `Player playerComponent`
- `PlayerRef playerRef`

#### Methods / Constructors

- **ctor** `getComponent(ref, this.mountComponentType)`
- **ctor** `getId()`
- **ctor** `getOwnerPlayerRef()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(playerRef == null)`
- **method** `public OnAdd(@Nonnull ComponentType<EntityStore, NPCMountComponent> mountRoleChangeComponentType)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `resetOriginalRoleMount(ref, store, commandBuffer, mountComponent)`
- **method** `void resetOriginalRoleMount(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull NPCMountComponent mountComponent)`  
  _static_
- **ctor** `setMountEntityId(networkId)`

