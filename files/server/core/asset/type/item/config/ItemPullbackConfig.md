# server/core/asset/type/item/config/ItemPullbackConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemPullbackConfig.java`

## Types

### class `ItemPullbackConfig`

```java
public class ItemPullbackConfig implements NetworkSerializable<ItemPullbackConfiguration> /* */
```

#### Fields

- `BuilderCodec<ItemPullbackConfig> CODEC`  
  _final_
- `Vector3f leftOffsetOverride`  
  _protected_
- `Vector3f leftRotationOverride`  
  _protected_
- `ItemPullbackConfiguration packet`
- `return packet`
- `Vector3f rightOffsetOverride`  
  _protected_
- `Vector3f rightRotationOverride`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ItemPullbackConfig()`
- **method** `public ItemPullbackConfig(Vector3f leftOffsetOverride, Vector3f leftRotationOverride, Vector3f rightOffsetOverride, Vector3f rightRotationOverride)`
- **method** `new ItemPullbackConfiguration()`
- **method** `ItemPullbackConfiguration toPacket()`  
  _public_

