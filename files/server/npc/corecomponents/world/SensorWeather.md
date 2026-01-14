# server/npc/corecomponents/world/SensorWeather.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorWeather.java`

## Types

### class `SensorWeather`

```java
public class SensorWeather extends SensorBase
```

#### Fields

- `boolean cachedResult`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `return null`
- `int prevWeatherIndex`  
  _protected_
- `return true`
- `String weatherAssetId`
- `int weatherIndex`
- `String[] weathers`  
  _final_

#### Methods / Constructors

- **ctor** `for(String weatherMatcher : this.weathers)`
- **ctor** `getId()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getWeathers(support)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `matchesWeather(weatherAssetId)`
- **method** `boolean matchesWeather(@Nullable String weather)`  
  _protected_
- **method** `public SensorWeather(@Nonnull BuilderSensorWeather builder, @Nonnull BuilderSupport support)`

