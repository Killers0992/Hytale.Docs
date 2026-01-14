# server/flock/PersistentFlockData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/PersistentFlockData.java`

## Types

### class `PersistentFlockData`

```java
public class PersistentFlockData implements Component<EntityStore> /* */
```

#### Fields

- `String[] blockedRoles`
- `BuilderCodec<PersistentFlockData> CODEC`  
  _final_
- `ObjectArrayList<String> combinedList`
- `PersistentFlockData data`
- `return data`
- `String[] flockAllowedRoles`  
  _private_
- `int maxGrowSize`  
  _private_
- `int size`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `void decreaseSize()`  
  _public_
- **ctor** `for(String blockedRole : blockedRoles)`
- **ctor** `getBlockedRoles()`
- **method** `PersistentFlockData> getComponentType()`
- **ctor** `getMaxGrowSize()`
- **method** `int getMaxGrowSize()`  
  _public_
- **ctor** `getPersistentFlockDataComponentType()`
- **method** `void increaseSize()`  
  _public_
- **method** `boolean isFlockAllowedRole(String role)`  
  _public_
- **method** `new ObjectArrayList(this.flockAllowedRoles.length)`
- **method** `public PersistentFlockData(@Nullable FlockAsset flockDefinition, @Nonnull String[] allowedRoles)`
- **method** `new PersistentFlockData()`
- **method** `private PersistentFlockData()`
- **ctor** `remove(blockedRole)`
- **ctor** `toArray(x$0 -> new String[x$0])`

