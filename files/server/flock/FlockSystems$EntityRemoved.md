# server/flock/FlockSystems$EntityRemoved.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/FlockSystems$EntityRemoved.java`

## Types

### class `EntityRemoved`

```java
public class EntityRemoved extends RefSystem<EntityStore> /* */
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `EntityGroup entityGroup`
- `EntityGroup> entityGroupComponentType`
- `Flock flock`
- `Flock> flockComponentType`
- `UUID flockId`
- `UUIDComponent> flockIdComponentType`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public EntityRemoved(ComponentType<EntityStore, Flock> flockComponentType)`
- **ctor** `getComponent(ref, this.entityGroupComponentType)`
- **ctor** `getComponent(ref, this.flockComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `log("Flock %s: Dissolving", flockId)`
- **ctor** `of(new ComponentType[] { this.flockIdComponentType, this.entityGroupComponentType, flockComponentType })`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setDissolved(true)`
- **ctor** `setRemovedStatus(Flock.FlockRemovedStatus.DISSOLVED)`
- **ctor** `setRemovedStatus(Flock.FlockRemovedStatus.UNLOADED)`

