# builtin/weather/commands/WeatherSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/commands/WeatherSetCommand.java`

## Types

### class `WeatherSetCommand`

```java
public class WeatherSetCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig config`
- `Message MESSAGE_COMMANDS_WEATHER_SET_FORCED_WEATHER_SET`  
  _final_
- `Weather weather`
- `RequiredArg<Weather> weatherArg`  
  _final_
- `String weatherName`
- `WeatherResource weatherResource`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **method** `void setForcedWeather(@Nonnull World world, @Nullable String forcedWeather, ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setForcedWeather(forcedWeather)`
- **ctor** `setForcedWeather(forcedWeather)`
- **ctor** `super("set", "server.commands.weather.set.desc")`
- **ctor** `translation("server.commands.weather.set.forcedWeatherSet")`
- **method** `public WeatherSetCommand()`

