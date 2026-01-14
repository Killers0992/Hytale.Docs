# server/core/asset/type/weather/config/Cloud.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/weather/config/Cloud.java`

## Types

### class `Cloud`

```java
public class Cloud implements NetworkSerializable<Cloud> /* */
```

#### Fields

- `BuilderCodec<Cloud> CODEC`  
  _final_
- `TimeColorAlpha[] colors`  
  _protected_
- `Cloud packet`
- `return packet`
- `TimeFloat[] speeds`  
  _protected_
- `String texture`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public Cloud(String texture, TimeColorAlpha[] colors, TimeFloat[] speeds)`
- **method** `protected Cloud()`
- **method** `new Cloud()`
- **method** `TimeColorAlpha[] getColors()`  
  _public_
- **method** `TimeFloat[] getSpeeds()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **ctor** `toColorAlphaMap(this.colors)`
- **ctor** `toFloatMap(this.speeds)`
- **method** `Cloud toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

