# server/npc/corecomponents/world/ActionTriggerSpawners.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionTriggerSpawners.java`

## Types

### class `ActionTriggerSpawners`

```java
public class ActionTriggerSpawners extends ActionBase
```

#### Fields

- `int count`  
  _final_
- `int i`
- `int j`
- `return null`
- `Vector3d parentPosition`
- `Ref<EntityStore> parentRef`  
  _protected_
- `TransformComponent parentTransformComponent`
- `double range`  
  _final_
- `double rangeSquared`  
  _final_
- `SpawnMarkerEntity> SPAWN_MARKER_ENTITY_COMPONENT_TYPE`
- `String spawner`  
  _final_
- `List<Ref<EntityStore>> spawners`
- `SpawnMarkerEntity spawnMarkerEntityComponent`
- `SpawnMarkerEntity spawnMarkerEntityComponent`
- `Ref<EntityStore> spawnMarkerRef`
- `Ref<EntityStore> spawnMarkerRef`
- `SpawnMarkerEntity targetMarkerEntityComponent`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `List<Ref<EntityStore>> triggerList`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionTriggerSpawners(@Nonnull BuilderActionTriggerSpawners builder, @Nonnull BuilderSupport support)`
- **ctor** `clear()`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **method** `Ref<EntityStore> filterMarker(@Nonnull Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int j = 0; j < spawners.size()`
- **ctor** `for(int i = 0; i < this.triggerList.size()`
- **ctor** `get(i)`
- **ctor** `getComponent(spawnMarkerRef, SPAWN_MARKER_ENTITY_COMPONENT_TYPE)`
- **ctor** `getComponent(spawnMarkerRef, SPAWN_MARKER_ENTITY_COMPONENT_TYPE)`
- **ctor** `getComponent(this.parentRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, SPAWN_MARKER_ENTITY_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCount(support)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRange(support)`
- **ctor** `getSpawner(support)`
- **ctor** `getSpawnMarkerList()`
- **ctor** `if(this.count <= 0)`
- **ctor** `if(spawnMarkerRef != null)`
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireSpawnMarkerDistance(this.range)`
- **ctor** `trigger(spawnMarkerRef, store)`
- **ctor** `trigger(spawnMarkerRef, store)`

