# server/core/asset/type/blocktype/config/StateData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/StateData.java`

## Types

### class `StateData`

```java
public class StateData
```

#### Fields

- `String> blockToState`
- `CodecMapCodec<StateData> CODEC`  
  _final_
- `BuilderCodec<StateData> DEFAULT_CODEC`  
  _final_
- `BuilderCodec.Builder<StateData> DEFAULT_CODEC_BUILDER`  
  _final_
- `String id`  
  _private_
- `int index`
- `String key`
- `String key`
- `String newName`
- `return newName`
- `return null`
- `return null`
- `return null`
- `String NULL_STATE_ID`  
  _final_
- `Integer> object2IntOpenHashMap`
- `String> object2ObjectOpenHashMap`
- `String> stateToBlock`

#### Methods / Constructors

- **method** `void addDefinitions()`  
  _static_
- **ctor** `build()`
- **method** `void copyFrom(@Nullable StateData state)`  
  _public_
- **method** `String generateBlockKey(@Nonnull AssetExtraInfo<String> extraInfo)`  
  _static_
- **ctor** `get(state)`
- **ctor** `get(blockTypeKey)`
- **method** `String getBlockForState(String state)`  
  _public_
- **ctor** `getBlockKeyForState(state)`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(key)`
- **ctor** `getKey()`
- **method** `String getStateForBlock(String blockTypeKey)`  
  _public_
- **ctor** `if(stateData.stateToBlock != null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `peekKey('_')`
- **method** `protected StateData()`
- **method** `public StateData(String id)`
- **method** `Integer> toPacket(@Nonnull BlockType current)`
- **method** `String toString()`  
  _public_

