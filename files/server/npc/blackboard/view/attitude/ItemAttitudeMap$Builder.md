# server/npc/blackboard/view/attitude/ItemAttitudeMap$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/attitude/ItemAttitudeMap$Builder.java`

## Types

### class `Builder`

```java
public class Builder
```

#### Fields

- `Attitude> groupMap`
- `return groupMap`
- `int index`
- `String key`
- `Attitude>[] map`
- `Set<String> set`

#### Methods / Constructors

- **method** `void addAttitudeGroup(@Nonnull ItemAttitudeGroup group)`  
  _private_
- **method** `void addAttitudeGroups(@Nonnull Map<String, ItemAttitudeGroup> groups)`  
  _public_
- **method** `ItemAttitudeMap build()`  
  _public_
- **ctor** `createGroupMap(group)`
- **method** `Attitude> createGroupMap(@Nonnull ItemAttitudeGroup group)`
- **ctor** `for(Attitude attitude : Attitude.VALUES)`
- **ctor** `for(String item : group)`
- **ctor** `getId()`
- **ctor** `getIndex(key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new ItemAttitudeMap(this.map)`
- **method** `void putGroups(@Nullable String[] group, Attitude targetAttitude, @Nonnull HashMap<String, Attitude> targetMap)`  
  _static_

