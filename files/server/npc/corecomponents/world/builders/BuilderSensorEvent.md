# server/npc/corecomponents/world/builders/BuilderSensorEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/builders/BuilderSensorEvent.java`

## Types

### class `BuilderSensorEvent`

```java
abstract class BuilderSensorEvent extends BuilderSensorBase
```

#### Fields

- `StringHolder lockOnTargetSlot`  
  _final_
- `DoubleHolder range`  
  _final_
- `EnumHolder<SensorEvent.EventSearchType> searchType`  
  _final_
- `String slot`

#### Methods / Constructors

- **method** `new DoubleHolder()`
- **method** `new EnumHolder()`
- **method** `SensorEvent.EventSearchType getEventSearchType(@Nonnull BuilderSupport support)`  
  _public_
- **method** `int getLockOnTargetSlot(@Nonnull BuilderSupport support)`  
  _public_
- **method** `double getRange(@Nonnull BuilderSupport support)`  
  _public_
- **ctor** `getTargetSlot(slot)`
- **ctor** `provideFeature(Feature.LiveEntity)`
- **method** `Builder<Sensor> readConfig(@Nonnull JsonElement data)`  
  _public_
- **method** `new StringHolder()`

