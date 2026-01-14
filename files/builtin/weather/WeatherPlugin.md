# builtin/weather/WeatherPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/WeatherPlugin.java`

## Types

### class `WeatherPlugin`

```java
public class WeatherPlugin extends JavaPlugin /* */
```

#### Fields

- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `WeatherPlugin instance`  
  _static_
- `return instance`
- `WeatherResource> weatherResourceType`
- `WeatherTracker> weatherTrackerComponentType`

#### Methods / Constructors

- **method** `WeatherPlugin get()`  
  _static_
- **ctor** `getEntityStoreRegistry()`
- **method** `WeatherResource> getWeatherResourceType()`
- **method** `WeatherTracker> getWeatherTrackerComponentType()`
- **ctor** `registerComponent(WeatherTracker.class, WeatherTracker::new)`
- **ctor** `registerResource(WeatherResource.class, WeatherResource::new)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `public WeatherPlugin(@Nonnull JavaPluginInit init)`

