# server/npc/instructions/Sensor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/Sensor.java`

## Types

### interface `Sensor`

```java
public interface Sensor extends RoleStateChange, IAnnotatedComponent, IComponentExecutionControl
```

#### Fields

- `Sensor NULL`  
  _final_

#### Methods / Constructors

- **method** `void done()`  
  _default_
- **method** `InfoProvider getSensorInfo()`
- **method** `boolean matches(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, double paramDouble, @Nonnull Store<EntityStore> paramStore)`
- **method** `new NullSensor()`

