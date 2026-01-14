# server/core/asset/type/environment/config/Environment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/environment/config/Environment.java`

## Types

### class `Environment`

```java
public class Environment implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, Environment>>, NetworkSerializable<WorldEnvironment> /* */
```

#### Fields

- `Environment>> ASSET_STORE`
- `return ASSET_STORE`
- `boolean blockModificationAllowed`  
  _protected_
- `WorldEnvironment cached`
- `return cached`
- `SoftReference<WorldEnvironment> cachedPacket`  
  _private_
- `Environment> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `IWeightedMap<WeatherForecast> DEFAULT_WEATHER_FORECAST`  
  _final_
- `return DEFAULT_WEATHER_FORECAST`
- `int environmentIndex`
- `return environmentIndex`
- `return false`
- `FluidParticle> fluidParticles`
- `Integer[] HOURS`  
  _final_
- `int HOURS_PER_DAY`  
  _final_
- `< HOURS_PER_DAY`
- `int i`
- `String id`  
  _protected_
- `int index`
- `int index`
- `FluidParticle> int2ObjectOpenHashMap`
- `WeightedMap.Builder<WeatherForecast> mapBuilder`
- `int MAX_KEY_HOUR`  
  _final_
- `WorldEnvironment packet`
- `return packet`
- `double spawnDensity`  
  _protected_
- `IntSet tags`
- `Environment that`
- `return true`
- `Environment UNKNOWN`  
  _final_
- `int UNKNOWN_ID`  
  _final_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `Color waterTint`  
  _protected_
- `Int2ObjectMap<IWeightedMap<WeatherForecast>> weatherForecasts`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `emptyMap()`
- **method** `public Environment(String id, Color waterTint, Map<String, FluidParticle> fluidParticles, Int2ObjectMap<IWeightedMap<WeatherForecast>> weatherForecasts, double spawnDensity)`
- **method** `protected Environment()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(that.id)`
- **ctor** `for(int i = 0; i < HOURS_PER_DAY; i++)`
- **ctor** `get()`
- **method** `Environment> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Environment>> getAssetStore()`
- **ctor** `getAssetStore(Environment.class)`
- **ctor** `getExpandedTagIndexes()`
- **method** `FluidParticle> getFluidParticles()`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(id)`
- **ctor** `getIndex(id)`
- **method** `int getIndexOrUnknown(String id, String message, Object... params)`  
  _static_
- **ctor** `getOrDefault(hour, DEFAULT_WEATHER_FORECAST)`
- **method** `double getSpawnDensity()`  
  _public_
- **ctor** `getUnknownFor("Unknown")`
- **method** `Environment getUnknownFor(final String unknownId)`  
  _static_
- **method** `Color getWaterTint()`  
  _public_
- **method** `IWeightedMap<WeatherForecast> getWeatherForecast(int hour)`  
  _public_
- **method** `Int2ObjectMap<IWeightedMap<WeatherForecast>> getWeatherForecasts()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(hour < 0 || hour > MAX_KEY_HOUR)`
- **ctor** `if(this.waterTint != null)`
- **ctor** `if(index != Integer.MIN_VALUE)`
- **ctor** `if(this.data != null)`
- **ctor** `if(environmentIndex == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("hour must be in range of 0 to " + MAX_KEY_HOUR)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **method** `boolean isBlockModificationAllowed()`  
  _public_
- **ctor** `logVarargs(message, params)`
- **ctor** `toHours()`
- **ctor** `toIntArray()`
- **method** `WorldEnvironment toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `valueOf(i)`
- **method** `new WorldEnvironment()`

