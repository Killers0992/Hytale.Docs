# server/npc/statetransition/StateTransitionController$PrioritisedActionList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/statetransition/StateTransitionController$PrioritisedActionList.java`

## Types

### class `PrioritisedActionList`

```java
final class PrioritisedActionList extends Record /* */ implements StateTransitionController.IActionListHolder /* */ implements StateTransitionController.IActionListHolder /* */
```

#### Fields

- `ActionList actionList`  
  _final_
- `int priority`  
  _final_

#### Methods / Constructors

- **method** `ActionList actionList()`  
  _public_
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **method** `boolean hasCompletedRun()`  
  _public_
- **ctor** `hasCompletedRun()`
- **method** `int hashCode()`  
  _final_
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `private PrioritisedActionList(int priority, ActionList actionList)`
- **method** `int priority()`  
  _public_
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
- **method** `String toString()`  
  _final_
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

