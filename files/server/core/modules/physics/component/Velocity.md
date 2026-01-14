# server/core/modules/physics/component/Velocity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/component/Velocity.java`

## Types

### class `Velocity`

```java
public class Velocity implements Component<EntityStore> /* */
```

#### Fields

- `Vector3d clientVelocity`  
  _final_
- `BuilderCodec<Velocity> CODEC`  
  _final_
- `VelocityConfig config`  
  _final_
- `List<Instruction> instructions`  
  _final_
- `ChangeVelocityType type`  
  _final_
- `Vector3d velocity`  
  _final_
- `Vector3d velocity`  
  _final_

#### Methods / Constructors

- **ctor** `add(force)`
- **ctor** `add(x, y, z)`
- **method** `void addForce(@Nonnull Vector3d force)`  
  _public_
- **method** `void addForce(double x, double y, double z)`  
  _public_
- **method** `void addInstruction(@Nonnull Vector3d velocity, @Nullable VelocityConfig config, @Nonnull ChangeVelocityType type)`  
  _public_
- **ctor** `assign(initialVelocity)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(this.velocity)`
- **method** `Vector3d assignVelocityTo(@Nonnull Vector3d vector)`  
  _public_
- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Vector3d getClientVelocity()`  
  _public_
- **method** `Velocity> getComponentType()`
- **method** `VelocityConfig getConfig()`  
  _public_
- **method** `List<Instruction> getInstructions()`  
  _public_
- **method** `double getSpeed()`  
  _public_
- **method** `ChangeVelocityType getType()`  
  _public_
- **method** `Vector3d getVelocity()`  
  _public_
- **method** `Vector3d getVelocity()`  
  _public_
- **ctor** `getVelocityComponentType()`
- **method** `double getX()`  
  _public_
- **ctor** `getX()`
- **method** `double getY()`  
  _public_
- **ctor** `getY()`
- **method** `double getZ()`  
  _public_
- **ctor** `getZ()`
- **method** `public Instruction(@Nonnull Vector3d velocity, @Nullable VelocityConfig config, @Nonnull ChangeVelocityType type)`
- **ctor** `length()`
- **method** `new ObjectArrayList()`
- **ctor** `set(0.0D, 0.0D, 0.0D)`
- **method** `void set(@Nonnull Vector3d newVelocity)`  
  _public_
- **method** `void set(double x, double y, double z)`  
  _public_
- **method** `void setClient(@Nonnull Vector3d newVelocity)`  
  _public_
- **method** `void setClient(double x, double y, double z)`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **ctor** `setX(x)`
- **method** `void setY(double y)`  
  _public_
- **ctor** `setY(y)`
- **method** `void setZ(double z)`  
  _public_
- **ctor** `setZ(z)`
- **method** `void setZero()`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `public Velocity(@Nonnull Velocity other)`
- **method** `public Velocity(@Nonnull Vector3d initialVelocity)`
- **method** `new Velocity(this)`
- **method** `public Velocity()`

### class `Instruction`

```java
final class Instruction
```

#### Fields

- `VelocityConfig config`  
  _final_
- `ChangeVelocityType type`  
  _final_
- `Vector3d velocity`  
  _final_

#### Methods / Constructors

- **method** `VelocityConfig getConfig()`  
  _public_
- **method** `ChangeVelocityType getType()`  
  _public_
- **method** `Vector3d getVelocity()`  
  _public_
- **method** `public Instruction(@Nonnull Vector3d velocity, @Nullable VelocityConfig config, @Nonnull ChangeVelocityType type)`

