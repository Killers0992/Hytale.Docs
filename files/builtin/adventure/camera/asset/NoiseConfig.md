# builtin/adventure/camera/asset/NoiseConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/NoiseConfig.java`

## Types

### class `NoiseConfig`

```java
public class NoiseConfig implements NetworkSerializable<NoiseConfig> /* */
```

#### Fields

- `float amplitude`  
  _protected_
- `ArrayCodec<NoiseConfig> ARRAY_CODEC`  
  _final_
- `ClampConfig clamp`  
  _protected_
- `BuilderCodec<NoiseConfig> CODEC`  
  _final_
- `BuilderCodec<ClampConfig> CODEC`  
  _final_
- `NoiseConfig config`
- `float frequency`  
  _protected_
- `int i`
- `float max`  
  _protected_
- `float min`  
  _protected_
- `NoiseConfig[] NOISE_CONFIGS`  
  _final_
- `return NOISE_CONFIGS`
- `Codec<NoiseType> NOISE_TYPE_CODEC`  
  _final_
- `ClampConfig NONE`  
  _final_
- `boolean normalize`  
  _protected_
- `NoiseConfig[] result`
- `return result`
- `int seed`  
  _protected_
- `NoiseType type`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(range -> { range.min = Math.min(range.min, range.max)`
- **ctor** `build()`
- **ctor** `build()`
- **method** `new ClampConfig()`
- **ctor** `ClampConfig(this.min, this.max, this.normalize)`
- **method** `new EnumCodec(NoiseType.class)`
- **ctor** `for(int i = 0; i < configs.length; i++)`
- **ctor** `max(range.min, range.max)`
- **ctor** `ofBuilderCodec(CODEC, x$0 -> new NoiseConfig[x$0])`
- **method** `NoiseConfig toPacket()`  
  _public_
- **method** `NoiseConfig[] toPacket(@Nullable NoiseConfig[] configs)`  
  _static_
- **ctor** `toPacket()`
- **method** `com.hypixel.hytale.protocol.ClampConfig toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `ClampConfig`

```java
static class ClampConfig implements NetworkSerializable<com.hypixel.hytale.protocol.ClampConfig> /* */
```

#### Fields

- `BuilderCodec<ClampConfig> CODEC`  
  _final_
- `float max`  
  _protected_
- `float min`  
  _protected_
- `ClampConfig NONE`  
  _final_
- `boolean normalize`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(range -> { range.min = Math.min(range.min, range.max)`
- **ctor** `build()`
- **method** `new ClampConfig()`
- **ctor** `ClampConfig(this.min, this.max, this.normalize)`
- **ctor** `max(range.min, range.max)`
- **method** `com.hypixel.hytale.protocol.ClampConfig toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

