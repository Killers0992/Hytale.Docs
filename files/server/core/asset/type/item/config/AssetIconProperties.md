# server/core/asset/type/item/config/AssetIconProperties.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/AssetIconProperties.java`

## Types

### class `AssetIconProperties`

```java
public class AssetIconProperties implements NetworkSerializable<AssetIconProperties> /* */
```

#### Fields

- `BuilderCodec<AssetIconProperties> CODEC`  
  _final_
- `AssetIconProperties packet`
- `return packet`
- `Vector3f rotation`  
  _private_
- `float scale`  
  _private_
- `Vector2f translation`  
  _private_

#### Methods / Constructors

- **ctor** `AssetIconProperties()`
- **method** `public AssetIconProperties(float scale, Vector2f translation, Vector3f rotation)`
- **method** `new AssetIconProperties()`
- **ctor** `build()`
- **method** `Vector3f getRotation()`  
  _public_
- **method** `float getScale()`  
  _public_
- **method** `Vector2f getTranslation()`  
  _public_
- **method** `AssetIconProperties toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

