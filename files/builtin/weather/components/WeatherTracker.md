# builtin/weather/components/WeatherTracker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/components/WeatherTracker.java`

## Types

### class `WeatherTracker`

```java
public class WeatherTracker implements Component<EntityStore>
```

#### Fields

- `BlockChunk blockChunkComponent`
- `int blockX`
- `int blockY`
- `int blockZ`
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `int environmentId`  
  _private_
- `return false`
- `boolean firstSendForWorld`  
  _private_
- `int forcedWeatherIndex`
- `Vector3i previousBlockPosition`  
  _final_
- `return true`
- `UpdateWeather updateWeather`  
  _final_
- `Vector3d vector`
- `int weatherIndexForEnvironment`
- `World world`
- `int y`

#### Methods / Constructors

- **ctor** `assign(other.previousBlockPosition)`
- **ctor** `clamp(blockY, 0, 319)`
- **method** `void clear()`  
  _public_
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `boolean consumeFirstSendForWorld()`  
  _public_
- **ctor** `getChunkRef()`
- **method** `WeatherTracker> getComponentType()`
- **ctor** `getEnvironment(blockX, y, blockZ)`
- **method** `int getEnvironmentId()`  
  _public_
- **ctor** `getForcedWeatherIndex()`
- **ctor** `getPosition()`
- **ctor** `getStore()`
- **method** `int getWeatherIndex()`  
  _public_
- **ctor** `getWeatherIndexForEnvironment(this.environmentId)`
- **ctor** `getWeatherTrackerComponentType()`
- **ctor** `getWorld()`
- **ctor** `if(forcedWeatherIndex != 0)`
- **ctor** `if(this.updateWeather.weatherIndex != weatherIndex)`
- **ctor** `if(this.firstSendForWorld)`
- **ctor** `sendWeatherIndex(playerRef, forcedWeatherIndex, transitionSeconds)`
- **ctor** `sendWeatherIndex(playerRef, weatherIndexForEnvironment, transitionSeconds)`
- **method** `void sendWeatherIndex(@Nonnull PlayerRef playerRef, int weatherIndex, float transitionSeconds)`  
  _public_
- **method** `void setWeatherIndex(@Nonnull PlayerRef playerRef, int weatherIndex)`  
  _public_
- **ctor** `updateEnvironment(transformComponent, componentAccessor)`
- **method** `void updateEnvironment(@Nonnull TransformComponent transformComponent, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void updateWeather(@Nonnull PlayerRef playerRef, @Nonnull WeatherResource weatherComponent, @Nonnull TransformComponent transformComponent, float transitionSeconds, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `new UpdateWeather(0, 10.0F)`
- **method** `new Vector3i()`
- **method** `private WeatherTracker(@Nonnull WeatherTracker other)`
- **method** `new WeatherTracker(this)`
- **method** `public WeatherTracker()`

