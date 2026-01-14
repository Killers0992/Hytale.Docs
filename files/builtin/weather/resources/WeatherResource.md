# builtin/weather/resources/WeatherResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/resources/WeatherResource.java`

## Types

### class `WeatherResource`

```java
public class WeatherResource implements Resource<EntityStore> /* */
```

#### Fields

- `Int2IntMap environmentWeather`  
  _final_
- `return false`
- `return false`
- `int forcedWeatherIndex`  
  _private_
- `float playerUpdateDelay`  
  _public_
- `int previousForcedWeatherIndex`  
  _private_
- `int previousHour`  
  _private_
- `return true`
- `return true`
- `float WEATHER_UPDATE_RATE_S`  
  _final_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `boolean compareAndSwapHour(int currentHour)`  
  _public_
- **method** `boolean consumeForcedWeatherChange()`  
  _public_
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `get(environmentId)`
- **method** `Int2IntMap getEnvironmentWeather()`  
  _public_
- **method** `int getForcedWeatherIndex()`  
  _public_
- **ctor** `getIndex(forcedWeather)`
- **method** `WeatherResource> getResourceType()`
- **method** `int getWeatherIndexForEnvironment(int environmentId)`  
  _public_
- **ctor** `getWeatherResourceType()`
- **method** `new Int2IntOpenHashMap()`
- **method** `void setForcedWeather(@Nullable String forcedWeather)`  
  _public_
- **method** `public WeatherResource()`
- **method** `new WeatherResource()`

