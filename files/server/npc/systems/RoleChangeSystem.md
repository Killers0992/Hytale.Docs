# server/npc/systems/RoleChangeSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleChangeSystem.java`

## Types

### class `RoleChangeSystem`

```java
public class RoleChangeSystem extends TickingSystem<EntityStore>
```

#### Fields

- `BeaconSupport> beaconSupportComponentType`
- `boolean changeAppearance`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Holder<EntityStore> holder`
- `HytaleLogger LOGGER`  
  _final_
- `NPCBlockEventSupport> npcBlockEventSupportComponentType`
- `NPCEntity npcComponent`
- `NPCEntityEventSupport> npcEntityEventSupportComponentType`
- `Ref<EntityStore> npcEntityReference`
- `PlayerBlockEventSupport> playerBlockEventSupportComponentType`
- `PlayerEntityEventSupport> playerEntityEventSupportComponentType`
- `Deque<RoleChangeRequest> queue`
- `Ref<EntityStore> reference`  
  _final_
- `RoleChangeRequest request`
- `Deque<RoleChangeRequest> requests`
- `Deque<RoleChangeSystem.RoleChangeRequest> requests`  
  _final_
- `Role role`
- `Role role`
- `RoleChangeQueue roleChangeQueue`
- `return roleChangeQueue`
- `RoleChangeQueue roleChangeQueueResource`
- `RoleChangeQueue> roleChangeQueueResourceType`
- `RoleChangeQueue roleChangeResource`
- `int roleIndex`  
  _final_
- `String state`  
  _final_
- `StateEvaluator> stateEvaluatorComponentType`
- `String subState`  
  _final_
- `Timers> timersComponentType`
- `ValueStore> valueStoreComponentType`

#### Methods / Constructors

- **ctor** `addAll(this.requests)`
- **ctor** `addEntity(holder, AddReason.LOAD)`
- **ctor** `catch(Exception e)`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `forEnclosingClass()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getResource(this.roleChangeQueueResourceType)`
- **method** `RoleChangeQueue> getResourceType()`
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getRoleChangeQueueResourceType()`
- **ctor** `if(request.changeAppearance)`
- **ctor** `if(request.state != null)`
- **ctor** `if(role != null)`
- **ctor** `log("Failed to change role: Could not re-add NPC entity to store")`
- **ctor** `poll()`
- **ctor** `removeEntity(request.reference, RemoveReason.UNLOAD)`
- **method** `void requestRoleChange(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, int roleIndex, boolean changeAppearance, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `void requestRoleChange(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, int roleIndex, boolean changeAppearance, @Nullable String state, @Nullable String subState, @Nonnull ComponentAccessor<EntityStore> store)`  
  _static_
- **method** `new RoleChangeQueue()`
- **method** `private RoleChangeRequest(@Nonnull Ref<EntityStore> reference, int roleIndex, boolean changeAppearance, @Nullable String state, @Nullable String subState)`
- **method** `public RoleChangeSystem(@Nonnull ResourceType<EntityStore, RoleChangeQueue> roleChangeQueueResourceType, @Nonnull ComponentType<EntityStore, BeaconSupport> beaconSupportComponentType, @Nonnull ComponentType<EntityStore, PlayerBlockEventSupport> playerBlockEventSupportComponentType, @Nonnull ComponentType<EntityStore, NPCBlockEventSupport> npcBlockEventSupportComponentType, @Nonnull ComponentType<EntityStore, PlayerEntityEventSupport> playerEntityEventSupportComponentType, @Nonnull ComponentType<EntityStore, NPCEntityEventSupport> npcEntityEventSupportComponentType, @Nonnull ComponentType<EntityStore, Timers> timersComponentType, @Nonnull ComponentType<EntityStore, StateEvaluator> stateEvaluatorComponentType, @Nonnull ComponentType<EntityStore, ValueStore> valueStoreComponentType)`
- **ctor** `setRole(null)`
- **ctor** `setRoleChangeRequested()`
- **ctor** `setRoleIndex(request.roleIndex)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tryRemoveComponent(this.beaconSupportComponentType)`
- **ctor** `tryRemoveComponent(this.playerBlockEventSupportComponentType)`
- **ctor** `tryRemoveComponent(this.npcBlockEventSupportComponentType)`
- **ctor** `tryRemoveComponent(this.playerEntityEventSupportComponentType)`
- **ctor** `tryRemoveComponent(this.npcEntityEventSupportComponentType)`
- **ctor** `tryRemoveComponent(this.timersComponentType)`
- **ctor** `tryRemoveComponent(this.stateEvaluatorComponentType)`
- **ctor** `tryRemoveComponent(this.valueStoreComponentType)`

### class `RoleChangeQueue`

```java
static class RoleChangeQueue implements Resource<EntityStore> /* */
```

#### Fields

- `Deque<RoleChangeSystem.RoleChangeRequest> requests`  
  _final_
- `RoleChangeQueue roleChangeQueue`
- `return roleChangeQueue`

#### Methods / Constructors

- **ctor** `addAll(this.requests)`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `RoleChangeQueue> getResourceType()`
- **ctor** `getRoleChangeQueueResourceType()`
- **method** `new RoleChangeQueue()`

### class `RoleChangeRequest`

```java
static class RoleChangeRequest
```

#### Fields

- `boolean changeAppearance`  
  _final_
- `Ref<EntityStore> reference`  
  _final_
- `int roleIndex`  
  _final_
- `String state`  
  _final_
- `String subState`  
  _final_

#### Methods / Constructors

- **method** `private RoleChangeRequest(@Nonnull Ref<EntityStore> reference, int roleIndex, boolean changeAppearance, @Nullable String state, @Nullable String subState)`

