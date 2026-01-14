# server/core/modules/entity/player/PlayerInput$RelativeMovement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerInput$RelativeMovement.java`

## Types

### class `RelativeMovement`

```java
public class RelativeMovement implements PlayerInput.InputUpdate /* */
```

#### Fields

- `Player playerComponent`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `double x`  
  _private_
- `double y`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **method** `void apply(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getReferenceTo(index)`
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `public RelativeMovement(double x, double y, double z)`
- **method** `void setX(double x)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setZ(double z)`  
  _public_

