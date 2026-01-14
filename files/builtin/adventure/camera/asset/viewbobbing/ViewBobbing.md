# builtin/adventure/camera/asset/viewbobbing/ViewBobbing.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/viewbobbing/ViewBobbing.java`

## Types

### class `ViewBobbing`

```java
public class ViewBobbing implements NetworkSerializable<ViewBobbing>, JsonAssetWithMap<MovementType, AssetMap<MovementType, ViewBobbing>> /* */
```

#### Fields

- `ViewBobbing> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `CameraShakeConfig firstPerson`  
  _protected_
- `MovementType id`  
  _protected_
- `Codec<MovementType> MOVEMENT_TYPE_CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new EnumCodec(MovementType.class)`
- **method** `MovementType getId()`  
  _public_
- **method** `ViewBobbing toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

