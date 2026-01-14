# builtin/weather/commands/WeatherGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/weather/commands/WeatherGetCommand.java`

## Types

### class `WeatherGetCommand`

```java
public class WeatherGetCommand extends AbstractWorldCommand /* */
```

#### Fields

- `int forcedWeatherIndex`
- `Message MESSAGE_COMMANDS_WEATHER_GET_FORCED_WEATHER`  
  _final_
- `Weather weatherAsset`
- `String weatherId`
- `WeatherResource weatherResource`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getAsset(forcedWeatherIndex)`
- **ctor** `getForcedWeatherIndex()`
- **ctor** `getId()`
- **ctor** `if(forcedWeatherIndex != 0)`
- **ctor** `super("get", "server.commands.weather.get.desc")`
- **ctor** `translation("server.commands.weather.get.getForcedWeather")`
- **method** `public WeatherGetCommand()`

