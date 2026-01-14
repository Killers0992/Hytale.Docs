# builtin/weather/systems/WeatherSystem$TickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/systems/WeatherSystem$TickingSystem.java`

## Types

### class `TickingSystem`

```java
public class TickingSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Environment> assetMap`
- `int currentHour`
- `Int2IntMap environmentWeather`
- `return false`
- `int index`
- `String key`
- `PlayerRef> PLAYER_REF_COMPONENT_TYPE`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `ThreadLocalRandom random`
- `int selectedWeatherIndex`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `float transitionSeconds`
- `WeatherResource> WEATHER_RESOURCE_TYPE`
- `WeatherTracker> WEATHER_TRACKER_COMPONENT_TYPE`
- `IWeightedMap<WeatherForecast> weatherForecast`
- `WeatherResource weatherResource`
- `WeatherResource weatherResource`
- `WeatherTracker weatherTrackerComponent`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `current()`
- **ctor** `getAssetMap()`
- **ctor** `getComponent(index, PLAYER_REF_COMPONENT_TYPE)`
- **ctor** `getComponent(index, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(index, WEATHER_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCurrentHour()`
- **ctor** `getEnvironmentWeather()`
- **ctor** `getIndex(key)`
- **ctor** `getKey()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(WEATHER_RESOURCE_TYPE)`
- **ctor** `getResource(WEATHER_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **ctor** `getWeatherForecast(currentHour)`
- **ctor** `getWeatherIndex()`
- **ctor** `if(weatherResource.playerUpdateDelay <= 0.0F)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `of(new ComponentType[] { PLAYER_REF_COMPONENT_TYPE, TRANSFORM_COMPONENT_TYPE, WEATHER_TRACKER_COMPONENT_TYPE })`
- **ctor** `put(index, selectedWeatherIndex)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

