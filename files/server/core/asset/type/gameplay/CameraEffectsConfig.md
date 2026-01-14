# server/core/asset/type/gameplay/CameraEffectsConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/CameraEffectsConfig.java`

## Types

### class `CameraEffectsConfig`

```java
public class CameraEffectsConfig
```

#### Fields

- `BuilderCodec<CameraEffectsConfig> CODEC`  
  _final_
- `String> damageEffectIds`
- `Int2IntMap damageEffectIndices`  
  _transient_
- `int effectIndex`
- `int key`

#### Methods / Constructors

- **ctor** `afterDecode(config -> { if (config.damageEffectIds != null)`
- **ctor** `build()`
- **method** `int getCameraEffectIndex(int damageCauseIndex)`  
  _public_
- **ctor** `getOrDefault(damageCauseIndex, -2147483648)`
- **method** `new Int2IntOpenHashMap()`
- **ctor** `put(key, effectIndex)`

