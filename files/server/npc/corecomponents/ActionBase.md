# server/npc/corecomponents/ActionBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/ActionBase.java`

## Types

### class `ActionBase`

```java
abstract class ActionBase extends AnnotatedComponentBase /* */ implements Action
```

#### Fields

- `boolean active`  
  _protected_
- `boolean once`  
  _protected_
- `boolean triggered`  
  _protected_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionBase(@Nonnull BuilderActionBase builderActionBase)`
- **method** `void activate(Role role, InfoProvider infoProvider)`  
  _public_
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void clearOnce()`  
  _public_
- **method** `void deactivate(Role role, InfoProvider infoProvider)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean isActivated()`  
  _public_
- **ctor** `isOnce()`
- **method** `boolean isTriggered()`  
  _public_
- **method** `boolean processDelay(float dt)`  
  _public_
- **ctor** `return(!this.once || !this.triggered)`
- **ctor** `setOnce()`
- **method** `void setOnce()`  
  _public_

