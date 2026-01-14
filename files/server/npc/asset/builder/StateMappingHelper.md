# server/npc/asset/builder/StateMappingHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/StateMappingHelper.java`

## Types

### class `StateMappingHelper`

```java
public class StateMappingHelper
```

#### Fields

- `int[] allMainStates`  
  _private_
- `boolean component`  
  _private_
- `Object2IntOpenHashMap<String> componentImportStateMappings`  
  _private_
- `boolean componentLocalStateAutoReset`  
  _private_
- `ArrayDeque<StateDepth> currentParentState`  
  _private_
- `String DEFAULT_STATE`  
  _final_
- `String DEFAULT_STATE_PARAMETER`  
  _final_
- `String DEFAULT_SUB_STATE`  
  _final_
- `String defaultComponentLocalState`  
  _private_
- `int defaultComponentLocalStateIndex`  
  _private_
- `String defaultSubState`  
  _private_
- `int depth`  
  _private_
- `int depth`  
  _final_
- `return false`
- `boolean hasStateEvaluator`  
  _private_
- `IStateMap helper`
- `IStateMap helper`
- `IStateMap helper`
- `int i`
- `Integer index`
- `int index`
- `return index`
- `int index`
- `return index`
- `int index`
- `return index`
- `int index`
- `return index`
- `ObjectIterator<Int2ObjectMap.Entry<IStateMap>> iterator`
- `StateMap mainStateMap`  
  _private_
- `StateMap map`
- `return map`
- `IStateMap map`
- `Int2ObjectMap.Entry<IStateMap> next`
- `return null`
- `boolean requiresStateEvaluator`  
  _private_
- `JsonElement resetValue`
- `SingletonStateMap singletonDefaultStateMap`  
  _private_
- `String state`
- `String state`  
  _final_
- `String STATE_CHANGE_RESET_PARAMETER`  
  _final_
- `Object2IntOpenHashMap<String> stateIndexMap`  
  _final_
- `int stateIndexSource`  
  _private_
- `String stateName`  
  _final_
- `Int2ObjectOpenHashMap<String> stateNameMap`  
  _final_
- `BitSet stateRequirers`  
  _private_
- `BitSet stateSensors`  
  _private_
- `BitSet stateSetters`  
  _private_
- `String string`
- `Integer subStateIndex`
- `Int2ObjectOpenHashMap<IStateMap> subStateMap`  
  _private_
- `StateStringValidator validator`
- `StateStringValidator validator`

#### Methods / Constructors

- **ctor** `accept(index, subStateIndex)`
- **ctor** `addComponentLocalStateMachine(this.defaultComponentLocalStateIndex)`
- **ctor** `andNot(this.stateSensors)`
- **ctor** `apply(state)`
- **ctor** `apply(index, subState)`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **ctor** `computeIfAbsent(index, v -> { /* */ StateMap map = new StateMap()`
- **method** `void decreaseDepth()`  
  _public_
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `expectBooleanElement(resetValue, "ResetOnStateChange")`
- **ctor** `for(int i = 0; i < states.size()`
- **ctor** `get()`
- **ctor** `get("ResetOnStateChange")`
- **ctor** `get(index)`
- **method** `int[] getAllMainStates()`  
  _public_
- **method** `void getAndPutIndex(String state, @Nullable String subState, @Nonnull BiConsumer<Integer, Integer> setter, @Nonnull Function<String, Integer> mainStateFunction, @Nonnull BiFunction<Integer, String, Integer> subStateFunction)`  
  _private_
- **method** `int getAndPutRequirerIndex(String targetState)`  
  _public_
- **method** `int getAndPutRequirerIndex(String targetState)`  
  _public_
- **method** `int getAndPutRequirerIndex(String param1String)`
- **method** `void getAndPutSensorIndex(String state, String subState, @Nonnull BiConsumer<Integer, Integer> setter)`  
  _public_
- **ctor** `getAndPutSensorIndex(this.defaultSubState)`
- **ctor** `getAndPutSensorIndex("start")`
- **method** `int getAndPutSensorIndex(String state)`  
  _public_
- **method** `int getAndPutSensorIndex(String state)`  
  _public_
- **method** `int getAndPutSensorIndex(String param1String)`
- **method** `void getAndPutSetterIndex(String state, String subState, @Nonnull BiConsumer<Integer, Integer> setter)`  
  _public_
- **ctor** `getAndPutSetterIndex(this.defaultSubState)`
- **ctor** `getAndPutSetterIndex("start")`
- **ctor** `getAndPutSetterIndex(this.defaultComponentLocalState)`
- **method** `int getAndPutSetterIndex(String targetState)`  
  _public_
- **method** `int getAndPutSetterIndex(String targetState)`  
  _public_
- **method** `int getAndPutSetterIndex(String param1String)`
- **method** `void getAndPutStateRequirerIndex(String state, String subState, @Nonnull BiConsumer<Integer, Integer> setter)`  
  _public_
- **ctor** `getAsString()`
- **method** `int getComponentImportStateIndex(String state)`  
  _public_
- **method** `String getCurrentParentState()`  
  _public_
- **method** `String getDefaultLocalState()`  
  _public_
- **method** `String getDefaultSubState()`  
  _public_
- **method** `int getHighestSubStateIndex(int mainStateIndex)`  
  _public_
- **ctor** `getInt(state)`
- **ctor** `getInt(name)`
- **ctor** `getInt(state)`
- **method** `int getOrCreateIndex(String name)`  
  _private_
- **ctor** `getOrCreateIndex(state)`
- **ctor** `getOrCreateIndex(targetState)`
- **ctor** `getOrCreateIndex(targetState)`
- **method** `int getStateIndex(String state)`  
  _public_
- **ctor** `getStateIndex(state)`
- **ctor** `getStateIndex(subState)`
- **method** `int getStateIndex(String state)`  
  _public_
- **method** `int getStateIndex(@Nonnull String state)`  
  _public_
- **method** `int getStateIndex(String param1String)`
- **method** `String getStateName(int index)`  
  _public_
- **ctor** `getStateName(index)`
- **ctor** `getStateName(subState)`
- **method** `String getStateName(int index)`  
  _public_
- **method** `String getStateName(int index)`  
  _public_
- **method** `String getStateName(int param1Int)`
- **ctor** `getSubState()`
- **method** `int getSubStateIndex(int index, String subState)`  
  _public_
- **method** `String getSubStateName(int index, int subState)`  
  _public_
- **ctor** `getValue()`
- **method** `boolean hasComponentStates()`  
  _public_
- **method** `boolean hasDefaultLocalState()`  
  _public_
- **ctor** `if(subState == null)`
- **ctor** `if(!this.hasStateEvaluator && this.requiresStateEvaluator)`
- **ctor** `if(state != null)`
- **ctor** `if(resetValue != null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `int importedStateCount()`  
  _public_
- **method** `void increaseDepth()`  
  _public_
- **method** `void initialiseComponentState(@Nonnull BuilderSupport support)`  
  _public_
- **method** `IStateMap initialiseDefaultSubStates(int index)`  
  _private_
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isComponent()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `boolean isEmpty()`  
  _public_
- **method** `boolean isEmpty()`
- **ctor** `mainStateOnly()`
- **ctor** `next()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `void optimise()`  
  _public_
- **ctor** `optimise()`
- **ctor** `optimise()`
- **method** `void optimise()`  
  _public_
- **method** `void optimise()`  
  _public_
- **method** `void optimise()`
- **ctor** `pop()`
- **ctor** `popComponent()`
- **method** `void popComponentState(@Nonnull BuilderSupport support)`  
  _public_
- **ctor** `put(name, index)`
- **ctor** `put(index, name)`
- **method** `void readComponentDefaultLocalState(@Nonnull JsonObject data)`  
  _public_
- **ctor** `readString(data, "DefaultState", null)`
- **ctor** `requireNonNull(this.mainStateMap)`
- **ctor** `requireNonNull(this.mainStateMap)`
- **ctor** `requireNonNull(this.mainStateMap)`
- **ctor** `requireNonNull(state, "State must not be null when fetching index")`
- **ctor** `return(this.component && this.mainStateMap != null)`
- **ctor** `return(this.defaultComponentLocalState != null)`
- **ctor** `set(index)`
- **ctor** `set(index)`
- **ctor** `set(index)`
- **method** `void setComponentImportStateMappings(@Nonnull JsonArray states)`  
  _public_
- **method** `void setDefaultSubState(String subState)`  
  _public_
- **method** `void setHasStateEvaluator()`  
  _public_
- **ctor** `setLocalStateMachineAutoReset()`
- **method** `void setNotComponent()`  
  _public_
- **method** `void setRequiresStateEvaluator()`  
  _public_
- **ctor** `setToNewComponent()`
- **ctor** `setValue(this.singletonDefaultStateMap)`
- **method** `new SingletonStateMap(this.defaultSubState)`
- **method** `private SingletonStateMap(String name)`
- **ctor** `size()`
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **method** `int size()`  
  _public_
- **method** `int size()`
- **method** `private StateDepth(int depth, String state)`
- **method** `new StateMap()`
- **method** `private StateMap()`
- **ctor** `toIntArray()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **method** `void validate(String configName, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, null, errors)`
- **method** `void validate(String configName, @Nullable String parent, @Nonnull List<String> errors)`  
  _public_
- **method** `void validate(String configName, String parent, List<String> errors)`  
  _public_
- **method** `void validate(String param1String1, String param1String2, List<String> param1List)`
- **ctor** `xor(this.stateSensors)`

### class `StateDepth`

```java
static class StateDepth
```

#### Fields

- `int depth`  
  _final_
- `String state`  
  _final_

#### Methods / Constructors

- **method** `private StateDepth(int depth, String state)`

### class `StateMap`

```java
static class StateMap implements IStateMap /* */
```

#### Fields

- `int index`
- `return index`
- `int index`
- `return index`
- `int index`
- `return index`
- `int index`
- `return index`
- `Object2IntOpenHashMap<String> stateIndexMap`  
  _final_
- `int stateIndexSource`  
  _private_
- `Int2ObjectOpenHashMap<String> stateNameMap`  
  _final_
- `BitSet stateRequirers`  
  _private_
- `BitSet stateSensors`  
  _private_
- `BitSet stateSetters`  
  _private_

#### Methods / Constructors

- **ctor** `andNot(this.stateSensors)`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `get(index)`
- **method** `int getAndPutRequirerIndex(String targetState)`  
  _public_
- **method** `int getAndPutSensorIndex(String state)`  
  _public_
- **method** `int getAndPutSetterIndex(String targetState)`  
  _public_
- **ctor** `getInt(name)`
- **ctor** `getInt(state)`
- **method** `int getOrCreateIndex(String name)`  
  _private_
- **ctor** `getOrCreateIndex(state)`
- **ctor** `getOrCreateIndex(targetState)`
- **ctor** `getOrCreateIndex(targetState)`
- **method** `int getStateIndex(String state)`  
  _public_
- **method** `String getStateName(int index)`  
  _public_
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `new Object2IntOpenHashMap()`
- **method** `void optimise()`  
  _public_
- **ctor** `put(name, index)`
- **ctor** `put(index, name)`
- **ctor** `requireNonNull(state, "State must not be null when fetching index")`
- **ctor** `set(index)`
- **ctor** `set(index)`
- **ctor** `set(index)`
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **method** `private StateMap()`
- **ctor** `trim()`
- **ctor** `trim()`
- **method** `void validate(String configName, @Nullable String parent, @Nonnull List<String> errors)`  
  _public_
- **ctor** `xor(this.stateSensors)`

### class `SingletonStateMap`

```java
static class SingletonStateMap implements IStateMap
```

#### Fields

- `return false`
- `String stateName`  
  _final_

#### Methods / Constructors

- **method** `int getAndPutRequirerIndex(String targetState)`  
  _public_
- **method** `int getAndPutSensorIndex(String state)`  
  _public_
- **method** `int getAndPutSetterIndex(String targetState)`  
  _public_
- **method** `int getStateIndex(@Nonnull String state)`  
  _public_
- **method** `String getStateName(int index)`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **method** `void optimise()`  
  _public_
- **method** `private SingletonStateMap(String name)`
- **method** `int size()`  
  _public_
- **method** `void validate(String configName, String parent, List<String> errors)`  
  _public_

### interface `IStateMap`

```java
static interface IStateMap
```

#### Methods / Constructors

- **method** `int getAndPutRequirerIndex(String param1String)`
- **method** `int getAndPutSensorIndex(String param1String)`
- **method** `int getAndPutSetterIndex(String param1String)`
- **method** `int getStateIndex(String param1String)`
- **method** `String getStateName(int param1Int)`
- **method** `boolean isEmpty()`
- **method** `void optimise()`
- **method** `int size()`
- **method** `void validate(String param1String1, String param1String2, List<String> param1List)`

