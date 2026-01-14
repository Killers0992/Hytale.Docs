# server/npc/asset/builder/BuilderSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderSupport.java`

## Types

### class `BuilderSupport`

```java
public class BuilderSupport
```

#### Fields

- `AlarmStore alarmStore`
- `SlotMapper beaconSlotMapper`  
  _final_
- `IntSet blackboardBlockSets`  
  _private_
- `IntSet blockSensorResetBlockSets`  
  _private_
- `IntArrayList blockSets`
- `BuilderManager builderManager`  
  _final_
- `int componentIndexSource`  
  _private_
- `IntStack componentIndexStack`  
  _private_
- `Int2IntMap componentLocalStateMachines`  
  _private_
- `int currentAttackIndex`  
  _private_
- `ComponentContext currentComponentContext`  
  _private_
- `int currentComponentIndex`  
  _private_
- `InstructionType currentInstructionContext`  
  _private_
- `StatePair[]> entry`
- `ExecutionContext executionContext`  
  _final_
- `SlotMapper flagSlotMapper`  
  _final_
- `Scope globalScope`  
  _private_
- `Holder<EntityStore> holder`  
  _final_
- `int i`
- `int i`
- `int i`
- `Instruction instruction`
- `Int2ObjectMap<String> instructionNameMappings`  
  _final_
- `List<Instruction> instructions`  
  _final_
- `Object2IntMap<String> instructionSlotMappings`  
  _final_
- `BitSet localStateMachineAutoResetStates`  
  _private_
- `StatePair[]>> modifiedStateMap`
- `NPCEntity npc`
- `EventSlotMapper<BlockEventType> npcBlockEventSlotMapper`  
  _private_
- `NPCEntity npcEntity`  
  _final_
- `EventSlotMapper<EntityEventType> npcEntityEventSlotMapper`  
  _private_
- `IntSet npcEventSets`
- `IntSet npcEventSets`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `SlotMapper parameterSlotMapper`  
  _final_
- `EventSlotMapper<BlockEventType> playerBlockEventSlotMapper`  
  _private_
- `EventSlotMapper<EntityEventType> playerEntityEventSlotMapper`  
  _private_
- `IntSet playerEventSets`
- `IntSet playerEventSets`
- `SlotMapper positionSlotMapper`  
  _final_
- `List<Timer> referenceList`
- `boolean requireLeashPosition`  
  _private_
- `boolean requiresAttitudeOverrideMemory`  
  _private_
- `StatePair result`
- `return result`
- `Builder<?> roleBuilder`  
  _final_
- `RoleStats roleStats`  
  _final_
- `SlotMapper searchRaySlotMapper`  
  _final_
- `StdScope sensorScope`  
  _final_
- `IntOpenHashSet set`
- `IntOpenHashSet set`
- `int slot`
- `return slot`
- `int slotCount`
- `int slotCount`
- `Instruction[] slots`
- `return slots`
- `Vector3d[] slots`
- `return slots`
- `StateEvaluator stateEvaluator`  
  _private_
- `StateMappingHelper stateHelper`  
  _final_
- `ArrayDeque<String> stateStack`  
  _final_
- `SlotMapper targetSlotMapper`  
  _final_
- `ReferenceSlotMapper<Timer> timerSlotMapper`  
  _final_
- `boolean trackInteractions`  
  _private_
- `ValueStore.Builder valueStoreBuilder`  
  _private_

#### Methods / Constructors

- **ctor** `add(blockSet)`
- **ctor** `add(blockSet)`
- **method** `void addComponentLocalStateMachine(int defaultState)`  
  _public_
- **method** `boolean[] allocateFlags()`  
  _public_
- **method** `Vector3d[] allocatePositionSlots()`  
  _public_
- **method** `return allocatePositionSlots(this.positionSlotMapper)`
- **method** `return allocatePositionSlots(this.searchRaySlotMapper)`
- **method** `Vector3d[] allocatePositionSlots(@Nonnull SlotMapper mapper)`  
  _static_
- **method** `Vector3d[] allocateSearchRayPositionSlots()`  
  _public_
- **method** `Tickable[] allocateTimers()`  
  _public_
- **method** `new BitSet()`
- **ctor** `Builder()`
- **ctor** `Builder()`
- **ctor** `Builder()`
- **method** `public BuilderSupport(BuilderManager builderManager, @Nonnull NPCEntity npcEntity, Holder<EntityStore> holder, ExecutionContext executionContext, @Nonnull Builder<?> roleBuilder, RoleStats roleStats)`
- **ctor** `createScope(npcEntity)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `for(int i = 0; i < slots.length; i++)`
- **ctor** `for(int i = 0; i < slots.length; i++)`
- **ctor** `get(i)`
- **method** `Alarm getAlarm(String name)`  
  _public_
- **ctor** `getAlarmStore()`
- **method** `int getBeaconMessageSlot(String name)`  
  _public_
- **method** `Object2IntMap<String> getBeaconSlotMappings()`  
  _public_
- **method** `IntSet getBlockChangeSets(BlockEventType type)`  
  _public_
- **method** `int getBlockEventSlot(BlockEventType type, int blockSet, double maxRange, boolean player)`  
  _public_
- **method** `IntList getBlockTypeBlackboardBlockSets()`  
  _public_
- **method** `BuilderManager getBuilderManager()`  
  _public_
- **method** `int getComponentIndex()`  
  _public_
- **method** `Int2IntMap getComponentLocalStateMachines()`  
  _public_
- **method** `ComponentContext getCurrentComponentContext()`  
  _public_
- **method** `InstructionType getCurrentInstructionContext()`  
  _public_
- **method** `String getCurrentStateName()`  
  _public_
- **ctor** `getDoubleSlot(name)`
- **method** `NPCEntity getEntity()`  
  _public_
- **method** `int getEntityEventSlot(EntityEventType type, int npcGroup, double maxRange, boolean player)`  
  _public_
- **method** `IntSet getEventNPCGroups(EntityEventType type)`  
  _public_
- **ctor** `getEventSlot(type, blockSet, maxRange)`
- **ctor** `getEventSlot(type, blockSet, maxRange)`
- **ctor** `getEventSlot(type, npcGroup, maxRange)`
- **ctor** `getEventSlot(type, npcGroup, maxRange)`
- **method** `ExecutionContext getExecutionContext()`  
  _public_
- **method** `int getFlagSlot(String name)`  
  _public_
- **method** `Scope getGlobalScope()`  
  _public_
- **method** `Holder<EntityStore> getHolder()`  
  _public_
- **method** `int getInstructionSlot(@Nullable String name)`  
  _public_
- **method** `Instruction[] getInstructionSlotMappings()`  
  _public_
- **ctor** `getInt(name)`
- **ctor** `getIntSlot(name)`
- **method** `BitSet getLocalStateMachineAutoResetStates()`  
  _public_
- **method** `StatePair getMappedStatePair(int index)`  
  _public_
- **ctor** `getNameMap()`
- **method** `int getNextAttackIndex()`  
  _public_
- **method** `EventSlotMapper<BlockEventType> getNPCBlockEventSlotMapper()`  
  _public_
- **method** `EventSlotMapper<EntityEventType> getNPCEntityEventSlotMapper()`  
  _public_
- **method** `int getParameterSlot(String name)`  
  _public_
- **method** `Builder<?> getParentSpawnable()`  
  _public_
- **method** `EventSlotMapper<BlockEventType> getPlayerBlockEventSlotMapper()`  
  _public_
- **method** `EventSlotMapper<EntityEventType> getPlayerEntityEventSlotMapper()`  
  _public_
- **method** `int getPositionSlot(String name)`  
  _public_
- **ctor** `getReference(name)`
- **ctor** `getReferenceList()`
- **method** `RoleStats getRoleStats()`  
  _public_
- **method** `int getSearchRaySlot(String name)`  
  _public_
- **method** `StdScope getSensorScope()`  
  _public_
- **ctor** `getSlot(name)`
- **ctor** `getSlot(name)`
- **ctor** `getSlot(name)`
- **ctor** `getSlot(name)`
- **ctor** `getSlot(name)`
- **ctor** `getSlot(name)`
- **ctor** `getSlotMappings()`
- **ctor** `getSlotMappings()`
- **method** `StateEvaluator getStateEvaluator()`  
  _public_
- **method** `StateMappingHelper getStateHelper()`  
  _public_
- **ctor** `getStateMappingHelper()`
- **ctor** `getStringSlot(name)`
- **method** `int getTargetSlot(String name)`  
  _public_
- **method** `Object2IntMap<String> getTargetSlotMappings()`  
  _public_
- **method** `Int2ObjectMap<String> getTargetSlotToNameMap()`  
  _public_
- **method** `Timer getTimerByName(String name)`  
  _public_
- **method** `ValueStore.Builder getValueStoreBuilder()`  
  _public_
- **method** `int getValueStoreDoubleSlot(String name)`  
  _public_
- **method** `int getValueStoreIntSlot(String name)`  
  _public_
- **method** `int getValueStoreStringSlot(String name)`  
  _public_
- **method** `boolean hasBlockEventSupport()`  
  _public_
- **method** `boolean hasComponentLocalStateMachines()`  
  _public_
- **method** `boolean hasEntityEventSupport()`  
  _public_
- **ctor** `if(this.componentLocalStateMachines == null)`
- **ctor** `if(slot == Integer.MIN_VALUE)`
- **ctor** `if(this.blockSensorResetBlockSets != null)`
- **ctor** `if(player)`
- **ctor** `if(player)`
- **method** `new IllegalArgumentException("Slot for putting instruction must be >= 0 and < the size of the list")`
- **method** `new Int2IntOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new IntArrayList()`
- **method** `new IntArrayList()`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **method** `boolean isTrackInteractions()`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `peek()`
- **ctor** `pop()`
- **method** `void popComponent()`  
  _public_
- **method** `void popCurrentStateName()`  
  _public_
- **ctor** `popInt()`
- **method** `void popModifiedStateMap()`  
  _public_
- **ctor** `push(this.currentComponentIndex)`
- **ctor** `push(currentStateName)`
- **method** `void pushCurrentStateName(@Nonnull String currentStateName)`  
  _public_
- **ctor** `put(name, slot)`
- **ctor** `put(slot, name)`
- **method** `void putInstruction(int slot, Instruction instruction)`  
  _public_
- **method** `void registerBlockSensorResetAction(int blockSet)`  
  _public_
- **ctor** `removeLast()`
- **method** `void requireAttitudeOverrideMemory()`  
  _public_
- **method** `void requireBlockTypeBlackboard(int blockSet)`  
  _public_
- **ctor** `requireNonNull(instruction, "Instruction cannot be null when putting instruction")`
- **ctor** `requireNonNull(result, "Result should not be null after iterating mapped state pairs")`
- **method** `boolean requiresAttitudeOverrideMemory()`  
  _public_
- **method** `boolean requiresBlockTypeBlackboard()`  
  _public_
- **method** `boolean requiresLeashPosition()`  
  _public_
- **ctor** `return(this.componentLocalStateMachines != null)`
- **ctor** `return(this.playerBlockEventSlotMapper != null || this.npcBlockEventSlotMapper != null)`
- **ctor** `return(this.playerEntityEventSlotMapper != null || this.npcEntityEventSlotMapper != null)`
- **ctor** `return(this.blackboardBlockSets != null)`
- **ctor** `set(slot, instruction)`
- **method** `void setCurrentComponentContext(ComponentContext currentComponentContext)`  
  _public_
- **method** `void setCurrentInstructionContext(InstructionType context)`  
  _public_
- **method** `void setGlobalScope(Scope scope)`  
  _public_
- **method** `void setLocalStateMachineAutoReset()`  
  _public_
- **method** `void setModifiedStateMap(@Nonnull StateMappingHelper helper, @Nonnull StatePair[] map)`  
  _public_
- **method** `void setRequireLeashPosition()`  
  _public_
- **method** `void setScope(Scope scope)`  
  _public_
- **ctor** `setScope(scope)`
- **method** `void setStateEvaluator(StateEvaluator stateEvaluator)`  
  _public_
- **method** `void setToNewComponent()`  
  _public_
- **ctor** `size()`
- **ctor** `slotCount()`
- **ctor** `slotCount()`
- **method** `new SlotMapper()`
- **method** `new SlotMapper()`
- **method** `new SlotMapper(true)`
- **method** `new SlotMapper()`
- **method** `new SlotMapper()`
- **method** `new SlotMapper()`
- **ctor** `toArray(x$0 -> new Tickable[x$0])`
- **ctor** `toArray(x$0 -> new Instruction[x$0])`
- **method** `void trackInteractions()`  
  _public_
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **method** `new Vector3d()`

