# server/core/modules/entity/player/PlayerInput.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerInput.java`

## Types

### class `PlayerInput`

```java
public class PlayerInput implements Component<EntityStore>
```

### interface `InputUpdate`

```java
static interface InputUpdate
```

#### Methods / Constructors

- **method** `void apply(CommandBuffer<EntityStore> param1CommandBuffer, ArchetypeChunk<EntityStore> param1ArchetypeChunk, int param1Int)`

### class `SetMovementStates`

```java
final class SetMovementStates extends Record implements InputUpdate
```

### class `SetClientVelocity`

```java
static class SetClientVelocity implements InputUpdate
```

#### Fields

- `Vector3d velocity`  
  _final_
- `Velocity velocityComponent`

#### Methods / Constructors

- **method** `void apply(CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **method** `Vector3d getVelocity()`  
  _public_
- **ctor** `setClient(this.velocity)`
- **method** `public SetClientVelocity(Vector3d velocity)`
- **method** `new Vector3d(velocity.x, velocity.y, velocity.z)`

### class `SetRiderMovementStates`

```java
final class SetRiderMovementStates extends Record implements InputUpdate
```

### class `SetHead`

```java
final class SetHead extends Record implements InputUpdate
```

### class `SetBody`

```java
final class SetBody extends Record implements InputUpdate
```

#### Fields

- `Direction direction`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `double x`  
  _private_
- `double x`  
  _private_
- `double x`  
  _private_
- `double y`  
  _private_
- `double y`  
  _private_
- `double y`  
  _private_
- `double z`  
  _private_
- `double z`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **method** `public AbsoluteMovement(double x, double y, double z)`
- **method** `void apply(CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **method** `void apply(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **method** `void apply(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **method** `void apply(CommandBuffer<EntityStore> commandBuffer, ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `assign(this.direction.pitch, this.direction.yaw, this.direction.roll)`
- **method** `Direction direction()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `getPosition()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **method** `double getX()`  
  _public_
- **method** `double getX()`  
  _public_
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `public RelativeMovement(double x, double y, double z)`
- **method** `public SetBody(Direction direction)`
- **method** `void setX(double x)`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setZ(double z)`  
  _public_
- **method** `void setZ(double z)`  
  _public_
- **method** `void setZ(double z)`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `public WishMovement(double x, double y, double z)`

### class `AbsoluteMovement`

```java
static class AbsoluteMovement implements InputUpdate
```

#### Fields

- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `double x`  
  _private_
- `double y`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **method** `public AbsoluteMovement(double x, double y, double z)`
- **method** `void apply(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setZ(double z)`  
  _public_

### class `RelativeMovement`

```java
static class RelativeMovement implements InputUpdate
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

### class `WishMovement`

```java
static class WishMovement implements InputUpdate
```

#### Fields

- `double x`  
  _private_
- `double y`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **method** `void apply(CommandBuffer<EntityStore> commandBuffer, ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setZ(double z)`  
  _public_
- **method** `public WishMovement(double x, double y, double z)`

