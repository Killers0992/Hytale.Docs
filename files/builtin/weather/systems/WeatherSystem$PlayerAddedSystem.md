# builtin/weather/systems/WeatherSystem$PlayerAddedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/systems/WeatherSystem$PlayerAddedSystem.java`

## Types

### class `PlayerAddedSystem`

```java
public class PlayerAddedSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `PlayerRef> PLAYER_REF_COMPONENT_TYPE`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `WeatherTracker> WEATHER_TRACKER_COMPONENT_TYPE`
- `WeatherTracker weatherTrackerComponent`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `ensureAndGetComponent(WEATHER_TRACKER_COMPONENT_TYPE)`
- **ctor** `ensureComponent(WEATHER_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `of(new ComponentType[] { PLAYER_REF_COMPONENT_TYPE, TRANSFORM_COMPONENT_TYPE })`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

