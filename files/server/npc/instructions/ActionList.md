# server/npc/instructions/ActionList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/ActionList.java`

## Types

### class `ActionList`

```java
public class ActionList
```

#### Fields

- `Action action`
- `int actionIndex`  
  _protected_
- `Action[] actions`  
  _final_
- `boolean atomic`  
  _protected_
- `boolean blocking`  
  _protected_
- `ActionList EMPTY_ACTION_LIST`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int i`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `int actionCount()`  
  _public_
- **method** `new ActionList(Action.EMPTY_ARRAY)`
- **method** `public ActionList(@Nonnull Action[] actions)`
- **ctor** `activate(role, sensorInfo)`
- **ctor** `activate(role, sensorInfo)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **ctor** `clearOnce()`
- **ctor** `deactivate(role, sensorInfo)`
- **ctor** `deactivate(role, sensorInfo)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(Action action : actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(int i = 0; i < this.actions.length; i++)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **ctor** `for(Action action : this.actions)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **method** `boolean hasCompletedRun()`  
  _public_
- **ctor** `if(this.blocking)`
- **method** `else if(this.atomic)`
- **ctor** `if(this.blocking)`
- **ctor** `if(this.actionIndex >= this.actions.length)`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `void onEndMotion()`  
  _public_
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **ctor** `requireNonNull(actions, "Action array in sequence must not be null")`
- **ctor** `requireNonNull(action, "Action in sequence can't be null")`
- **ctor** `return(this.actionIndex >= this.actions.length)`
- **method** `void setAtomic(boolean atomic)`  
  _public_
- **method** `void setBlocking(boolean blocking)`  
  _public_
- **method** `void setContext(IAnnotatedComponent parent)`  
  _public_
- **ctor** `setContext(parent, i)`
- **method** `void setOnce()`  
  _public_
- **ctor** `setOnce()`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

