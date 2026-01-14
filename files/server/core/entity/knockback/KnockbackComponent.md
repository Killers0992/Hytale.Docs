# server/core/entity/knockback/KnockbackComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/knockback/KnockbackComponent.java`

## Types

### class `KnockbackComponent`

```java
public class KnockbackComponent implements Component<EntityStore>
```

#### Fields

- `KnockbackComponent component`
- `return component`
- `float duration`  
  _private_
- `int i`
- `DoubleList modifiers`  
  _private_
- `float timer`  
  _private_
- `Vector3d velocity`  
  _private_
- `VelocityConfig velocityConfig`  
  _private_
- `ChangeVelocityType velocityType`  
  _private_

#### Methods / Constructors

- **ctor** `add(modifier)`
- **method** `void addModifier(double modifier)`  
  _public_
- **method** `void applyModifiers()`  
  _public_
- **ctor** `clear()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new DoubleArrayList()`
- **ctor** `for(int i = 0; i < this.modifiers.size()`
- **method** `KnockbackComponent> getComponentType()`
- **method** `float getDuration()`  
  _public_
- **ctor** `getKnockbackComponentType()`
- **method** `float getTimer()`  
  _public_
- **method** `Vector3d getVelocity()`  
  _public_
- **method** `VelocityConfig getVelocityConfig()`  
  _public_
- **method** `ChangeVelocityType getVelocityType()`  
  _public_
- **method** `void incrementTimer(float time)`  
  _public_
- **method** `new KnockbackComponent()`
- **method** `void setDuration(float duration)`  
  _public_
- **method** `void setTimer(float time)`  
  _public_
- **method** `void setVelocity(@Nonnull Vector3d velocity)`  
  _public_
- **method** `void setVelocityConfig(@Nullable VelocityConfig velocityConfig)`  
  _public_
- **method** `void setVelocityType(ChangeVelocityType velocityType)`  
  _public_

