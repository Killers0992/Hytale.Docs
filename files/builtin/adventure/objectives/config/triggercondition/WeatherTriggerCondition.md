# builtin/adventure/objectives/config/triggercondition/WeatherTriggerCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/triggercondition/WeatherTriggerCondition.java`

## Types

### class `WeatherTriggerCondition`

```java
public class WeatherTriggerCondition extends ObjectiveLocationTriggerCondition /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<WeatherTriggerCondition> CODEC`  
  _final_
- `int currentWeatherIndex`
- `int environmentIndex`
- `return false`
- `int i`
- `int index`
- `String key`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `WeatherResource> WEATHER_RESOURCE_RESOURCE_TYPE`
- `String[] weatherIds`  
  _protected_
- `int[] weatherIndexes`  
  _protected_
- `WeatherResource weatherResource`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < weatherTriggerCondition.weatherIds.length; i++)`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getIndex(key)`
- **ctor** `getResource(WEATHER_RESOURCE_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **ctor** `getStore()`
- **ctor** `getWeatherIndexForEnvironment(environmentIndex)`
- **ctor** `getWorld()`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `boolean isConditionMet(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, ObjectiveLocationMarker objectiveLocationMarker)`  
  _public_
- **ctor** `sort(weatherTriggerCondition.weatherIndexes)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

