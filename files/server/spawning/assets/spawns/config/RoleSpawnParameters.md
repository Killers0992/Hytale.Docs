# server/spawning/assets/spawns/config/RoleSpawnParameters.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/assets/spawns/config/RoleSpawnParameters.java`

## Types

### class `RoleSpawnParameters`

```java
public class RoleSpawnParameters implements IWeightedElement /* */
```

#### Fields

- `BuilderCodec<RoleSpawnParameters> CODEC`  
  _final_
- `RoleSpawnParameters[] EMPTY_ARRAY`  
  _final_
- `String flockDefinitionId`  
  _protected_
- `int flockDefinitionIndex`  
  _protected_
- `String id`  
  _protected_
- `int index`
- `int index`
- `int index`
- `String spawnBlockSet`  
  _protected_
- `int spawnBlockSetIndex`  
  _protected_
- `String spawnFluidTag`  
  _protected_
- `int spawnFluidTagIndex`  
  _protected_
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(parameters -> { if (parameters.spawnBlockSet != null)`
- **ctor** `build()`
- **method** `FlockAsset getFlockDefinition()`  
  _public_
- **method** `String getFlockDefinitionId()`  
  _public_
- **method** `int getFlockDefinitionIndex()`  
  _public_
- **ctor** `getFlockDefinitionIndex()`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(parameters.spawnBlockSet)`
- **ctor** `getIndex(this.flockDefinitionId)`
- **ctor** `getOrCreateTagIndex(parameters.spawnFluidTag)`
- **method** `String getSpawnBlockSet()`  
  _public_
- **method** `int getSpawnBlockSetIndex()`  
  _public_
- **method** `int getSpawnFluidTagIndex()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `if(this.flockDefinitionIndex == Integer.MIN_VALUE && this.flockDefinitionId != null)`
- **method** `new IllegalArgumentException("Unknown key! " + parameters.spawnBlockSet)`
- **method** `new IllegalArgumentException("Unknown key! " + this.flockDefinitionId)`
- **method** `public RoleSpawnParameters(String id, double weight, String spawnBlockSet, String flockDefinitionId)`
- **method** `protected RoleSpawnParameters()`
- **method** `String toString()`  
  _public_

