# server/npc/corecomponents/entity/SensorCount.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/SensorCount.java`

## Types

### class `SensorCount`

```java
public class SensorCount extends SensorBase
```

#### Fields

- `int[] count`
- `int[] excludeGroups`  
  _final_
- `return false`
- `boolean findPlayers`  
  _protected_
- `boolean haveExcludeGroups`  
  _final_
- `boolean haveIncludeGroups`  
  _final_
- `int[] includeGroups`  
  _final_
- `int maxCount`  
  _final_
- `double maxRange`  
  _final_
- `int minCount`  
  _final_
- `double minRange`  
  _final_
- `return null`
- `double[] range`
- `int roleIndex`
- `return true`

#### Methods / Constructors

- **method** `boolean filterNPC(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `for(int group : groups)`
- **ctor** `getCount(support)`
- **ctor** `getExcludeGroups()`
- **ctor** `getIncludeGroups()`
- **ctor** `getRange(support)`
- **ctor** `getRoleIndex()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `groupListHasPlayer(this.includeGroups)`
- **method** `boolean groupListHasPlayer(@Nonnull int[] groups)`  
  _static_
- **ctor** `if(this.haveIncludeGroups)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireEntityDistanceSorted(this.maxRange)`
- **ctor** `requirePlayerDistanceSorted(this.maxRange)`
- **method** `public SensorCount(@Nonnull BuilderSensorCount builderSensorCount, @Nonnull BuilderSupport support)`

