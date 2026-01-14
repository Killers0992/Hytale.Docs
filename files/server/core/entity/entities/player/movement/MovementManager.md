# server/core/entity/entities/player/movement/MovementManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/movement/MovementManager.java`

## Types

### class `MovementManager`

```java
public class MovementManager implements Component<EntityStore>
```

#### Fields

- `MovementSettings defaultSettings`  
  _protected_
- `MovementSettings> MASTER_DEFAULT`
- `MovementConfig movementConfig`
- `int movementConfigIndex`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `MovementSettings settings`  
  _protected_
- `World world`

#### Methods / Constructors

- **ctor** `applyDefaultSettings()`
- **method** `void applyDefaultSettings()`  
  _public_
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `getAsset(movementConfigIndex)`
- **method** `MovementManager> getComponentType()`
- **method** `MovementSettings getDefaultSettings()`  
  _public_
- **ctor** `getDragCoefficient()`
- **ctor** `getMass()`
- **ctor** `getMovementConfigIndex()`
- **ctor** `getMovementManagerComponentType()`
- **method** `MovementSettings getSettings()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `isInvertedGravity()`
- **method** `public MovementManager()`
- **method** `public MovementManager(@Nonnull MovementManager other)`
- **method** `new MovementManager(this)`
- **method** `new MovementSettings(other.defaultSettings)`
- **method** `new MovementSettings(other.settings)`
- **method** `new MovementSettings(this.defaultSettings)`
- **ctor** `refreshDefaultSettings(ref, componentAccessor)`
- **method** `void refreshDefaultSettings(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void resetDefaultsAndUpdate(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void setDefaultSettings(MovementSettings settings, @Nonnull PhysicsValues physicsValues, GameMode gameMode)`  
  _public_
- **ctor** `this()`
- **method** `String toString()`  
  _public_
- **method** `void update(@Nonnull PacketHandler playerPacketHandler)`  
  _public_

