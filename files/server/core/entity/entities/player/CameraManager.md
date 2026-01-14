# server/core/entity/entities/player/CameraManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/CameraManager.java`

## Types

### class `CameraManager`

```java
public class CameraManager implements Component<EntityStore>
```

#### Fields

- `Vector2d lastScreenPoint`  
  _private_
- `Vector3i lastTargetBlock`  
  _private_
- `Vector3i> mousePressedPosition`
- `Vector3i> mouseReleasedPosition`
- `MouseButtonState> mouseStates`

#### Methods / Constructors

- **method** `public CameraManager(@Nonnull CameraManager other)`
- **method** `new CameraManager(this)`
- **method** `public CameraManager()`
- **ctor** `clear()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `get(mouseButtonType)`
- **ctor** `get(mouseButtonType)`
- **ctor** `getCameraManagerComponentType()`
- **method** `CameraManager> getComponentType()`
- **method** `Vector3i getLastMouseButtonPressedPosition(MouseButtonType mouseButtonType)`  
  _public_
- **method** `Vector3i getLastMouseButtonReleasedPosition(MouseButtonType mouseButtonType)`  
  _public_
- **method** `Vector2d getLastScreenPoint()`  
  _public_
- **method** `Vector3i getLastTargetBlock()`  
  _public_
- **method** `MouseButtonState getMouseButtonState(MouseButtonType mouseButtonType)`  
  _public_
- **ctor** `getOrDefault(mouseButtonType, MouseButtonState.Released)`
- **method** `void handleMouseButtonState(MouseButtonType mouseButtonType, MouseButtonState state, Vector3i targetBlock)`  
  _public_
- **ctor** `put(mouseButtonType, state)`
- **ctor** `put(mouseButtonType, targetBlock)`
- **ctor** `put(mouseButtonType, targetBlock)`
- **method** `void resetCamera(@Nonnull PlayerRef ref)`  
  _public_
- **method** `void setLastBlockPosition(Vector3i targetBlock)`  
  _public_
- **method** `void setLastScreenPoint(Vector2d lastScreenPoint)`  
  _public_
- **ctor** `this()`
- **method** `String toString()`  
  _public_

