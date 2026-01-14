# server/core/modules/physics/component/PhysicsValues.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/component/PhysicsValues.java`

## Types

### class `PhysicsValues`

```java
public class PhysicsValues implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<PhysicsValues> CODEC`  
  _final_
- `double DEFAULT_DRAG_COEFFICIENT`  
  _final_
- `boolean DEFAULT_INVERTED_GRAVITY`  
  _final_
- `double DEFAULT_MASS`  
  _final_
- `double dragCoefficient`  
  _protected_
- `boolean invertedGravity`  
  _protected_
- `double mass`  
  _protected_
- `Double ZERO`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `PhysicsValues> getComponentType()`
- **method** `PhysicsValues getDefault()`  
  _static_
- **method** `double getDragCoefficient()`  
  _public_
- **method** `double getMass()`  
  _public_
- **ctor** `getPhysicsValuesComponentType()`
- **method** `boolean isInvertedGravity()`  
  _public_
- **method** `public PhysicsValues()`
- **method** `public PhysicsValues(@Nonnull PhysicsValues other)`
- **method** `public PhysicsValues(double mass, double dragCoefficient, boolean invertedGravity)`
- **method** `new PhysicsValues()`
- **method** `new PhysicsValues(this)`
- **method** `void replaceValues(@Nonnull PhysicsValues other)`  
  _public_
- **method** `void resetToDefault()`  
  _public_
- **method** `void scale(float scale)`  
  _public_
- **ctor** `this(1.0D, 0.5D, false)`
- **method** `String toString()`  
  _public_
- **ctor** `valueOf(0.0D)`

