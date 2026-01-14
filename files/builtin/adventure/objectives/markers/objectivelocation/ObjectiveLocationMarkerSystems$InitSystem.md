# builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarkerSystems$InitSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarkerSystems$InitSystem.java`

## Types

### class `InitSystem`

```java
public class InitSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Objective activeObjective`
- `Objective activeObjective`
- `ObjectiveLocationMarkerAsset markerAsset`
- `Model model`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveLocationMarker> objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker objectLocationMarkerComponent`
- `Query<EntityStore> query`  
  _final_
- `Vector3f rotation`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `getActiveObjective()`
- **ctor** `getAsset(objectiveLocationMarkerComponent.objectiveLocationMarkerId)`
- **ctor** `getComponent(ref, this.objectiveLocationMarkerComponent)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponent(ref, this.modelComponentType)`
- **ctor** `getComponent(ref, this.objectiveLocationMarkerComponent)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getModel()`
- **ctor** `getObjectiveDataStore()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `if(markerAsset == null)`
- **ctor** `if(objectiveLocationMarkerComponent.activeObjectiveUUID != null)`
- **ctor** `if(activeObjective == null)`
- **method** `public InitSystem(@Nonnull ComponentType<EntityStore, ObjectiveLocationMarker> objectiveLocationMarkerComponent)`
- **ctor** `loadObjective(objectiveLocationMarkerComponent.activeObjectiveUUID, store)`
- **ctor** `log("Failed to find ObjectiveLocationMarker '%s'. Entity removed!", objectiveLocationMarkerComponent.objectiveLocationMarkerId)`
- **ctor** `log("Failed to load Objective with UUID '%s'. Entity removed!", objectiveLocationMarkerComponent.activeObjectiveUUID)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setActiveObjective(activeObjective)`
- **ctor** `unloadObjective(objectLocationMarkerComponent.activeObjectiveUUID)`

