# server/core/asset/type/environment/config/WeatherForecast.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/environment/config/WeatherForecast.java`

## Types

### class `WeatherForecast`

```java
public class WeatherForecast implements IWeightedElement /* */
```

#### Fields

- `BuilderCodec<WeatherForecast> CODEC`  
  _final_
- `WeatherForecast[] EMPTY_ARRAY`  
  _final_
- `String weatherId`  
  _protected_
- `int weatherIndex`  
  _transient_
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getIndex(this.weatherId)`
- **method** `String getWeatherId()`  
  _public_
- **method** `int getWeatherIndex()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `String toString()`  
  _public_
- **method** `public WeatherForecast(String weatherId, double weight)`
- **method** `protected WeatherForecast()`

