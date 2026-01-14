# procedurallib/json/CoordinateRotatorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/CoordinateRotatorJsonLoader.java`

## Types

### class `CoordinateRotatorJsonLoader`

```java
public class CoordinateRotatorJsonLoader extends SeedResource> /* */ extends JsonLoader<K, CoordinateRotator> /* */
```

#### Fields

- `String KEY_ORIGIN_X`  
  _final_
- `String KEY_ORIGIN_Y`  
  _final_
- `String KEY_ORIGIN_Z`  
  _final_
- `String KEY_PITCH`  
  _final_
- `String KEY_ROTATE`  
  _final_
- `String KEY_YAW`  
  _final_
- `double originX`
- `double originY`
- `double originZ`
- `double pitch`
- `double yaw`

#### Methods / Constructors

- **method** `new CoordinateOriginRotator(pitch, yaw, originX, originY, originZ)`
- **method** `new CoordinateRotator(pitch, yaw)`
- **method** `public CoordinateRotatorJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `CoordinateRotator load()`  
  _public_
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_ORIGIN_X`  
  _final_
- `String KEY_ORIGIN_Y`  
  _final_
- `String KEY_ORIGIN_Z`  
  _final_
- `String KEY_PITCH`  
  _final_
- `String KEY_ROTATE`  
  _final_
- `String KEY_YAW`  
  _final_

