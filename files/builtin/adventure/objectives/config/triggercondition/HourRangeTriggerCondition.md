# builtin/adventure/objectives/config/triggercondition/HourRangeTriggerCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/triggercondition/HourRangeTriggerCondition.java`

## Types

### class `HourRangeTriggerCondition`

```java
public class HourRangeTriggerCondition extends ObjectiveLocationTriggerCondition /* */
```

#### Fields

- `BuilderCodec<HourRangeTriggerCondition> CODEC`  
  _final_
- `int currentHour`
- `int maxHour`  
  _protected_
- `int minHour`  
  _protected_
- `WorldTimeResource> WORLD_TIME_RESOURCE_RESOURCE_TYPE`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getCurrentHour()`
- **ctor** `getResourceType()`
- **ctor** `if(this.minHour > this.maxHour)`
- **method** `boolean isConditionMet(@Nonnull ComponentAccessor<EntityStore> componentAccessor, Ref<EntityStore> ref, ObjectiveLocationMarker objectiveLocationMarker)`  
  _public_
- **ctor** `return(currentHour >= this.minHour || currentHour < this.maxHour)`
- **ctor** `return(currentHour >= this.minHour && currentHour < this.maxHour)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

