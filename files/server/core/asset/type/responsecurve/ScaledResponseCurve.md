# server/core/asset/type/responsecurve/ScaledResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/ScaledResponseCurve.java`

## Types

### class `ScaledResponseCurve`

```java
abstract class ScaledResponseCurve implements JsonAssetWithMap<String, DefaultAssetMap<String, ScaledResponseCurve>> /* */
```

#### Fields

- `ScaledResponseCurve> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_

#### Methods / Constructors

- **method** `double computeY(double paramDouble)`  
  _abstract_
- **method** `String getId()`  
  _public_
- **ctor** `register(Priority.DEFAULT, "Default", ScaledXResponseCurve.class, ScaledXResponseCurve.CODEC)`
- **ctor** `register("Switch", ScaledSwitchResponseCurve.class, ScaledSwitchResponseCurve.CODEC)`
- **method** `public ScaledResponseCurve(String id)`
- **method** `protected ScaledResponseCurve()`
- **method** `String toString()`  
  _public_

