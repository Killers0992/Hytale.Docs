# server/flock/FlockMembershipSystems$EntityRef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/FlockMembershipSystems$EntityRef.java`

## Types

### class `EntityRef`

```java
public class EntityRef extends RefSystem<EntityStore> /* */
```

#### Fields

- `EntityGroup entityGroup`
- `EntityGroup entityGroupComponent`
- `EnumSet<RoleDebugFlags> flags`
- `Flock flock`
- `Flock flockComponent`
- `PersistentFlockData flockData`
- `PersistentFlockData flockData`
- `UUID flockId`
- `UUID flockId`
- `FlockMembership flockMembershipComponent`
- `FlockMembership flockMembershipComponent`
- `FlockMembership> flockMembershipComponentType`
- `Ref<EntityStore> flockRef`
- `Ref<EntityStore> flockReference`
- `Holder<EntityStore> holder`
- `Ref<EntityStore> interimLeader`
- `FlockMembership interimLeaderMembership`
- `Ref<EntityStore> leader`
- `FlockMembership membership`
- `Ref<EntityStore> newLeader`
- `NPCEntity npcComponent`
- `FlockMembership oldLeaderComponent`
- `Ref<EntityStore> oldLeaderRef`
- `PersistentFlockData persistentFlockData`
- `Role role`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `add(ref)`
- **ctor** `addEntity(holder, AddReason.LOAD)`
- **ctor** `decreaseSize()`
- **method** `new EntityGroup()`
- **method** `public EntityRef(@Nonnull ComponentType<EntityStore, FlockMembership> flockMembershipComponentType)`
- **method** `new Flock()`
- **ctor** `getComponent(ref, this.flockMembershipComponentType)`
- **ctor** `getComponent(oldLeaderRef, this.flockMembershipComponentType)`
- **ctor** `getComponent(ref, this.flockMembershipComponentType)`
- **ctor** `getComponent(newLeader, this.flockMembershipComponentType)`
- **ctor** `getComponent(interimLeader, this.flockMembershipComponentType)`
- **ctor** `getDebugFlags()`
- **ctor** `getFlockData()`
- **ctor** `getFlockData()`
- **ctor** `getFlockId()`
- **ctor** `getFlockRef()`
- **ctor** `getLeaderRef()`
- **ctor** `getLeaderRef()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRefFromUUID(flockId)`
- **ctor** `getRole()`
- **ctor** `getUuid()`
- **ctor** `if(flockReference != null)`
- **ctor** `if(persistentFlockData != null)`
- **ctor** `if(flockData != null)`
- **ctor** `if(oldLeaderComponent != null)`
- **ctor** `if(newLeader == null)`
- **ctor** `if(flockData != null)`
- **method** `else if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(interimLeader != null)`
- **ctor** `if(interimLeaderMembership == null)`
- **ctor** `if(npcComponent != null)`
- **ctor** `if(role != null)`
- **method** `new IllegalStateException("Member is missing FlockMembership component!")`
- **method** `void joinOrCreateFlock(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `markChunkNeedsSaving(oldLeaderRef, store)`
- **ctor** `markChunkNeedsSaving(leader, store)`
- **ctor** `markChunkNeedsSaving(ref, store)`
- **ctor** `markNeedsSave(ref, store, flock)`
- **ctor** `markNeedsSave(newLeader, store, flockComponent)`
- **method** `void markNeedsSave(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull Flock flockComponent)`  
  _static_
- **ctor** `markNeedsSave(interimLeader, store, flockComponent)`
- **ctor** `newHolder()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `remove(ref)`
- **ctor** `remove(ref)`
- **ctor** `removeEntity(flockRef, RemoveReason.REMOVE)`
- **ctor** `removeEntity(flockRef, RemoveReason.REMOVE)`
- **ctor** `setFlockData(persistentFlockData)`
- **ctor** `setFlockRef(flockReference)`
- **ctor** `setInterimLeader(store, flockMembershipComponent, entityGroup, ref, flock, flockId)`
- **ctor** `setInterimLeader(store, interimLeaderMembership, entityGroupComponent, interimLeader, flockComponent, flockId)`
- **method** `void setInterimLeader(@Nonnull Store<EntityStore> store, @Nonnull FlockMembership interimLeaderMembership, @Nonnull EntityGroup entityGroup, Ref<EntityStore> interimLeader, @Nonnull Flock flockComponent, @Nonnull UUID flockId)`  
  _static_
- **ctor** `setLeaderRef(ref)`
- **ctor** `setLeaderRef(newLeader)`
- **ctor** `setLeaderRef(interimLeader)`
- **ctor** `setMembershipType(FlockMembership.Type.MEMBER)`
- **ctor** `setMembershipType(FlockMembership.Type.LEADER)`
- **ctor** `setMembershipType(FlockMembership.Type.INTERIM_LEADER)`
- **ctor** `testMembers(FlockMembershipSystems::canBecomeLeader, true)`
- **ctor** `testMembers(member -> true, true)`
- **ctor** `tryRemoveEntity(flockRef, RemoveReason.UNLOAD)`
- **ctor** `unload()`

