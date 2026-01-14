# server/npc/statetransition/StateTransitionController.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/statetransition/StateTransitionController.java`

## Types

### class `StateTransitionController`

```java
public class StateTransitionController
```

### interface `IActionListHolder`

```java
static interface IActionListHolder extends RoleStateChange
```

#### Methods / Constructors

- **method** `boolean canExecute(Ref<EntityStore> param1Ref, Role param1Role, InfoProvider param1InfoProvider, double param1Double, Store<EntityStore> param1Store)`
- **method** `void clearOnce()`
- **method** `boolean execute(Ref<EntityStore> param1Ref, Role param1Role, InfoProvider param1InfoProvider, double param1Double, Store<EntityStore> param1Store)`
- **method** `boolean hasCompletedRun()`

### class `PrioritisedActionList`

```java
final class PrioritisedActionList extends Record implements IActionListHolder
```

#### Fields

- `ActionList actionList`  
  _final_
- `StateTransitionController.PrioritisedActionList actionList`
- `List<StateTransitionController.PrioritisedActionList> actionLists`  
  _final_
- `int currentIndex`  
  _private_
- `return false`
- `return false`
- `return false`
- `int i`
- `int priority`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `ActionList actionList()`  
  _public_
- **ctor** `add(initialActionList)`
- **method** `void addActionList(int priority, ActionList actionList)`  
  _private_
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **method** `private CompositeActionList(StateTransitionController.PrioritisedActionList initialActionList)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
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
- **ctor** `hasCompletedRun()`
- **method** `boolean hasCompletedRun()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `new ObjectArrayList()`
- **method** `private PrioritisedActionList(int priority, ActionList actionList)`
- **method** `int priority()`  
  _public_
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `String toString()`  
  _final_
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

### class `CompositeActionList`

```java
static class CompositeActionList implements IActionListHolder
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

