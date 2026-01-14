# server/npc/corecomponents/utility/ActionRandom.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/ActionRandom.java`

## Types

### class `ActionRandom`

```java
public class ActionRandom extends ActionBase /* */
```

#### Fields

- `WeightedAction[] actions`  
  _final_
- `WeightedAction[] availableActions`  
  _final_
- `int availableActionsCount`  
  _protected_
- `WeightedAction current`  
  _protected_
- `return false`
- `boolean finished`
- `return finished`
- `int i`
- `int length`
- `double totalWeight`  
  _protected_
- `return true`

#### Methods / Constructors

- **method** `public ActionRandom(@Nonnull BuilderActionRandom builder, @Nonnull BuilderSupport support)`
- **ctor** `activate(role, sensorInfo)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **ctor** `clearOnce()`
- **ctor** `deactivate(role, sensorInfo)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(int i = 1; i < this.availableActionsCount && this.totalWeight >= 0.0D; i++)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `for(WeightedAction action : this.actions)`
- **ctor** `getWeight()`
- **ctor** `getWeight()`
- **ctor** `getWeight()`
- **ctor** `if(this.current == null)`
- **ctor** `if(finished)`
- **method** `new IllegalArgumentException("WeightedAction in Random actions list can't be null")`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `nextDouble()`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **ctor** `return(this.availableActionsCount > 0)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **ctor** `toArray(x$0 -> new WeightedAction[x$0])`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

