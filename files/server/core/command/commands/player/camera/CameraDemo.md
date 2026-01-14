# server/core/command/commands/player/camera/CameraDemo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/camera/CameraDemo.java`

## Types

### class `CameraDemo`

```java
public class CameraDemo
```

#### Fields

- `int blockId`
- `int blockId`
- `CameraManager cameraManager`
- `CameraManager cameraManagerComponent`
- `ServerCameraSettings cameraSettings`  
  _final_
- `ServerCameraSettings cameraSettings`
- `return cameraSettings`
- `EventRegistry eventRegistry`  
  _final_
- `CameraDemo INSTANCE`  
  _final_
- `boolean isActive`  
  _private_
- `String key`
- `String key`
- `Vector3i lastTargetBlock`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Vector3i targetBlock`
- `return true`
- `return true`
- `return true`
- `World world`
- `int x`
- `int x`
- `int x`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `void activate()`  
  _public_
- **method** `new CameraDemo()`
- **ctor** `createServerCameraSettings()`
- **method** `ServerCameraSettings createServerCameraSettings()`  
  _static_
- **method** `void deactivate()`  
  _public_
- **method** `new Direction(0.0F, -1.5707964F, 0.0F)`
- **ctor** `enable()`
- **ctor** `forEach(this::onAddNewPlayer)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **ctor** `getPlayerRef()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getWorld()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **ctor** `if(this.isActive)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `void onAddNewPlayer(@Nonnull PlayerRef player)`  
  _private_
- **method** `void onPlayerMouseButton(@Nonnull PlayerMouseButtonEvent event)`  
  _private_
- **ctor** `register(PlayerMouseButtonEvent.class, this::onPlayerMouseButton)`
- **ctor** `resetCamera(p)`
- **method** `new ServerCameraSettings()`
- **ctor** `setBlock(x, y, z, blockId)`
- **ctor** `setBlock(x, y, z, 0)`
- **ctor** `setBlock(x, y, z, blockId)`
- **ctor** `shutdown()`
- **method** `new Vector3f(0.0F, 1.0F, 0.0F)`

