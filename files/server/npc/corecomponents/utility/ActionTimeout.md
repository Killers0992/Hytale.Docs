# server/npc/corecomponents/utility/ActionTimeout.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/ActionTimeout.java`

## Types

### class `ActionTimeout`

```java
public class ActionTimeout extends ActionWithDelay implements IAnnotatedComponentCollection
```

#### Fields

- `Action action`  
  _final_
- `boolean delayAfter`  
  _final_
- `return false`
- `return true`

#### Methods / Constructors

- **method** `public ActionTimeout(@Nonnull BuilderActionTimeout builderActionTimeout, @Nonnull BuilderSupport builderSupport)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `clearDelay()`
- **ctor** `clearDelay()`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **method** `int componentCount()`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAction(builderSupport)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `if(this.delayAfter)`
- **ctor** `if(this.delayAfter)`
- **method** `new IndexOutOfBoundsException()`
- **ctor** `isDelayAfter()`
- **ctor** `isDelaying()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `prepareDelay()`
- **ctor** `prepareDelay()`
- **ctor** `prepareDelay()`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

