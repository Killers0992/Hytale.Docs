# builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarker.java`

## Types

### class `ObjectiveLocationMarker`

```java
public class ObjectiveLocationMarker implements Component<EntityStore>
```

#### Fields

- `Objective activeObjective`  
  _private_
- `UUID activeObjectiveUUID`  
  _protected_
- `ObjectiveLocationMarkerArea area`  
  _protected_
- `BuilderCodec<ObjectiveLocationMarker> CODEC`  
  _final_
- `int[] environmentIndexes`  
  _protected_
- `ObjectiveLocationMarker marker`
- `return marker`
- `String objectiveLocationMarkerId`  
  _protected_
- `ObjectiveLocationTriggerCondition[] triggerConditions`  
  _protected_
- `UntrackObjective untrackPacket`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `cancelObjective(this.activeObjectiveUUID, store)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Objective getActiveObjective()`  
  _public_
- **method** `ObjectiveLocationMarkerArea getArea()`  
  _public_
- **method** `ObjectiveLocationMarker> getComponentType()`
- **ctor** `getEnvironmentIndexes()`
- **ctor** `getObjectiveLocationMarkerComponentType()`
- **method** `String getObjectiveLocationMarkerId()`  
  _public_
- **ctor** `getRotatedArea(yaw, 0.0F)`
- **ctor** `getTriggerConditions()`
- **method** `UntrackObjective getUntrackPacket()`  
  _public_
- **method** `public ObjectiveLocationMarker()`
- **method** `public ObjectiveLocationMarker(String objectiveLocationMarkerId)`
- **method** `new ObjectiveLocationMarker(this.objectiveLocationMarkerId)`
- **method** `void setActiveObjective(Objective activeObjective)`  
  _public_
- **method** `void setActiveObjectiveUUID(UUID activeObjectiveUUID)`  
  _public_
- **method** `void setObjectiveLocationMarkerId(String objectiveLocationMarkerId)`  
  _public_
- **method** `void setUntrackPacket(@Nonnull UntrackObjective untrackPacket)`  
  _public_
- **method** `void updateLocationMarkerValues(@Nonnull ObjectiveLocationMarkerAsset objectiveLocationMarkerAsset, float yaw, @Nonnull Store<EntityStore> store)`  
  _public_

