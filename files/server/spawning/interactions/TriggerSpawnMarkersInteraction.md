# server/spawning/interactions/TriggerSpawnMarkersInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/interactions/TriggerSpawnMarkersInteraction.java`

## Types

### class `TriggerSpawnMarkersInteraction`

```java
public class TriggerSpawnMarkersInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<TriggerSpawnMarkersInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `int count`  
  _private_
- `int i`
- `int j`
- `String markerType`  
  _private_
- `return null`
- `Vector3d position`
- `double range`  
  _private_
- `double rangeSquared`  
  _private_
- `Ref<EntityStore> self`
- `EntityStore> spatialResource`
- `ObjectArrayList<Ref<EntityStore>> spawners`
- `SpawnMarkerEntity spawnMarkerEntityComponent`
- `SpawnMarkerEntity spawnMarkerEntityComponent`
- `Ref<EntityStore> spawnMarkerRef`
- `Ref<EntityStore> spawnMarkerRef`
- `SpawnMarkerEntity targetMarkerEntityComponent`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `ObjectArrayList<Ref<EntityStore>> triggerList`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Ref<EntityStore> filterMarker(@Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d position, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _protected_
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `for(int j = 0; j < spawners.size()`
- **ctor** `for(int i = 0; i < triggerList.size()`
- **ctor** `get(i)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `if(this.count == 0)`
- **ctor** `if(spawnMarkerRef != null)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`

