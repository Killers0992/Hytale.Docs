# server/npc/asset/builder/StateMappingHelper$SingletonStateMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/StateMappingHelper$SingletonStateMap.java`

## Types

### class `SingletonStateMap`

```java
class SingletonStateMap implements StateMappingHelper.IStateMap /* */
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

