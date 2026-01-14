# server/npc/corecomponents/utility/SensorRandom.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/SensorRandom.java`

## Types

### class `SensorRandom`

```java
public class SensorRandom extends SensorBase /* */
```

#### Fields

- `return false`
- `double[] falseDuration`
- `double maxFalseDuration`  
  _final_
- `double maxTrueDuration`  
  _final_
- `double minFalseDuration`  
  _final_
- `double minTrueDuration`  
  _final_
- `return null`
- `double remainingDuration`  
  _protected_
- `boolean state`  
  _protected_
- `double[] trueDuration`

#### Methods / Constructors

- **ctor** `getFalseRange(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTrueRange(support)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `pickNextDuration()`
- **ctor** `pickNextDuration()`
- **method** `double pickNextDuration()`  
  _protected_
- **ctor** `randomBoolean()`
- **ctor** `randomRange(this.minFalseDuration, this.maxFalseDuration)`
- **method** `public SensorRandom(@Nonnull BuilderSensorRandom builder, @Nonnull BuilderSupport support)`

