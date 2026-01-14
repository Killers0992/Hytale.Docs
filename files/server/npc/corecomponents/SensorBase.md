# server/npc/corecomponents/SensorBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/SensorBase.java`

## Types

### class `SensorBase`

```java
abstract class SensorBase extends AnnotatedComponentBase implements Sensor
```

#### Fields

- `boolean once`  
  _final_
- `boolean triggered`  
  _protected_
- `return true`

#### Methods / Constructors

- **method** `void clearOnce()`  
  _public_
- **ctor** `getOnce()`
- **method** `boolean isTriggered()`  
  _public_
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean processDelay(float dt)`  
  _public_
- **ctor** `return(!this.once || !this.triggered)`
- **method** `public SensorBase(@Nonnull BuilderSensorBase builderSensorBase)`
- **method** `void setOnce()`  
  _public_

