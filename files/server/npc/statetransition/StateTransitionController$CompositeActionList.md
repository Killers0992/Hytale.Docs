# server/npc/statetransition/StateTransitionController$CompositeActionList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/statetransition/StateTransitionController$CompositeActionList.java`

## Types

### class `CompositeActionList`

```java
class CompositeActionList implements StateTransitionController.IActionListHolder /* */
```

#### Fields

- `StateTransitionController.PrioritisedActionList actionList`
- `List<StateTransitionController.PrioritisedActionList> actionLists`  
  _final_
- `int currentIndex`  
  _private_
- `return false`
- `return false`
- `return false`
- `int i`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(initialActionList)`
- **method** `void addActionList(int priority, ActionList actionList)`  
  _private_
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **method** `private CompositeActionList(StateTransitionController.PrioritisedActionList initialActionList)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `for(int i = 0; i < this.actionLists.size()`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `for(StateTransitionController.PrioritisedActionList actionList : this.actionLists)`
- **ctor** `get(this.currentIndex)`
- **method** `boolean hasCompletedRun()`  
  _public_
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `new ObjectArrayList()`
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

