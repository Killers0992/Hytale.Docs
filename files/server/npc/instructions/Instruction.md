# server/npc/instructions/Instruction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/Instruction.java`

## Types

### class `Instruction`

```java
public class Instruction implements RoleStateChange, IAnnotatedComponentCollection
```

#### Fields

- `ActionList actions`  
  _final_
- `BodyMotion bodyMotion`  
  _final_
- `boolean continueAfter`  
  _protected_
- `int count`
- `return count`
- `DebugSupport debugSupport`
- `Instruction[] EMPTY_ARRAY`  
  _final_
- `return false`
- `HeadMotion headMotion`  
  _final_
- `int i`
- `int index`  
  _protected_
- `int index`
- `int index`
- `Instruction[] instructionList`  
  _final_
- `boolean invertTreeModeResult`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `String name`  
  _final_
- `IAnnotatedComponent parent`  
  _protected_
- `Instruction parentTreeModeStep`  
  _protected_
- `Sensor sensor`  
  _final_
- `InfoProvider sensorInfo`
- `String tag`  
  _final_
- `String tag`
- `return tag`
- `boolean traceSensorFails`
- `boolean treeMode`  
  _final_
- `return true`
- `FAIL uuid`
- `SUCC uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `double weight`  
  _final_

#### Methods / Constructors

- **ctor** `accept(instruction)`
- **ctor** `accept(instruction, obj)`
- **ctor** `accept(instruction, t, u, v)`
- **ctor** `actionCount()`
- **ctor** `addField("Name: " + this.name)`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **ctor** `clearOnce()`
- **ctor** `clearOnce()`
- **method** `int componentCount()`  
  _public_
- **method** `Instruction createRootInstruction(Instruction[] instructions, @Nonnull BuilderSupport support)`  
  _static_
- **ctor** `done()`
- **ctor** `done()`
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **method** `void execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, dt, store)`
- **method** `void executeActions(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `executeActions(ref, role, sensorInfo, dt, store)`
- **ctor** `for(Instruction instruction : this.instructionList)`
- **ctor** `for(int i = 0; i < this.instructionList.length; i++)`
- **ctor** `for(Instruction instruction : this.instructionList)`
- **ctor** `for(Instruction instruction : this.instructionList)`
- **ctor** `for(Instruction instruction : this.instructionList)`
- **ctor** `for(Instruction instruction : this.instructionList)`
- **ctor** `forEachInstruction(Instruction::loaded, role)`
- **ctor** `forEachInstruction(Instruction::spawned, role)`
- **ctor** `forEachInstruction(Instruction::unloaded, role)`
- **ctor** `forEachInstruction(Instruction::removed, role)`
- **ctor** `forEachInstruction(Instruction::teleported, role, from, to)`
- **ctor** `forEachInstruction(Instruction::clearOnce)`
- **method** `void forEachInstruction(@Nonnull Consumer<Instruction> instructionConsumer)`  
  _protected_
- **method** `void forEachInstruction(@Nonnull BiConsumer<Instruction, T> instructionConsumer, T obj)`
- **method** `void forEachInstruction(@Nonnull QuadConsumer<Instruction, T, U, V> instructionConsumer, T t, U u, V v)`
- **ctor** `getActionList(support)`
- **ctor** `getBodyMotion(support)`
- **method** `BodyMotion getBodyMotion()`  
  _public_
- **ctor** `getChance(support)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `getComponent(index - 1)`
- **ctor** `getDebugSupport()`
- **method** `String getDebugTag()`  
  _public_
- **ctor** `getDebugTag()`
- **ctor** `getHeadMotion(support)`
- **method** `HeadMotion getHeadMotion()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `void getInfo(Role role, @Nonnull ComponentInfo holder)`  
  _public_
- **ctor** `getInstructionSlot(this.name)`
- **ctor** `getInstructionSlot(this.name)`
- **method** `String getLabel()`  
  _public_
- **ctor** `getLogger()`
- **ctor** `getName()`
- **method** `IAnnotatedComponent getParent()`  
  _public_
- **method** `Sensor getSensor()`  
  _public_
- **ctor** `getSensorInfo()`
- **ctor** `getSimpleName()`
- **ctor** `getTag()`
- **method** `double getWeight()`  
  _public_
- **ctor** `if(instructionList != null)`
- **ctor** `if(this.bodyMotion != null)`
- **ctor** `if(tag != null)`
- **ctor** `if(traceSensorFails)`
- **ctor** `if(this.instructionList.length > 0)`
- **ctor** `if(this.headMotion == null && this.bodyMotion == null)`
- **ctor** `if(this.parentTreeModeStep != null)`
- **ctor** `if(!this.treeMode)`
- **method** `new IndexOutOfBoundsException()`
- **method** `private Instruction(Instruction[] instructionList, @Nonnull BuilderSupport support)`
- **method** `public Instruction(@Nonnull BuilderInstruction builder, Sensor sensor, @Nullable Instruction[] instructionList, @Nonnull BuilderSupport support)`
- **method** `new Instruction(instructions, support)`
- **ctor** `isContinueAfter()`
- **method** `boolean isContinueAfter()`  
  _public_
- **ctor** `isInvertTreeModeResult(support)`
- **ctor** `isTraceSensorFails()`
- **ctor** `isTreeMode()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **ctor** `loaded(role)`
- **ctor** `loaded(role)`
- **ctor** `loaded(role)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `notifyChildSensorMatch()`
- **method** `void notifyChildSensorMatch()`  
  _public_
- **ctor** `notifySensorMatch()`
- **ctor** `onCompleted(role)`
- **method** `void onCompleted(@Nonnull Role role)`  
  _public_
- **method** `void onEndMotion()`  
  _public_
- **ctor** `onEndMotion()`
- **ctor** `onMatched(role)`
- **method** `void onMatched(@Nonnull Role role)`  
  _public_
- **ctor** `preComputeSteering(ref, role, sensorInfo, store)`
- **ctor** `preComputeSteering(ref, role, sensorInfo, store)`
- **ctor** `putInstruction(index, this)`
- **ctor** `putInstruction(index, this)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **ctor** `registerWithSupport(role)`
- **ctor** `registerWithSupport(role)`
- **ctor** `registerWithSupport(role)`
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **ctor** `removed(role)`
- **ctor** `removed(role)`
- **ctor** `removed(role)`
- **method** `void reset()`  
  _public_
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setLastFailingSensor(this.sensor)`
- **ctor** `setLastFailingSensor(null)`
- **ctor** `setLastFailingSensor(null)`
- **ctor** `setOnce()`
- **ctor** `setOnce()`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **ctor** `spawned(role)`
- **ctor** `spawned(role)`
- **ctor** `spawned(role)`
- **ctor** `swapTreeModeSteps(this)`
- **ctor** `swapTreeModeSteps(this.parentTreeModeStep)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **ctor** `teleported(role, from, to)`
- **ctor** `teleported(role, from, to)`
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`
- **ctor** `unloaded(role)`
- **ctor** `unloaded(role)`
- **ctor** `unloaded(role)`

