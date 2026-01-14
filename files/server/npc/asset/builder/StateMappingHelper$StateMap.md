# server/npc/asset/builder/StateMappingHelper$StateMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/StateMappingHelper$StateMap.java`

## Types

### class `StateMap`

```java
class StateMap implements StateMappingHelper.IStateMap /* */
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

