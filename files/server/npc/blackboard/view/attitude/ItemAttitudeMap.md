# server/npc/blackboard/view/attitude/ItemAttitudeMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/attitude/ItemAttitudeMap.java`

## Types

### class `ItemAttitudeMap`

```java
public class ItemAttitudeMap
```

#### Fields

- `Attitude> attitudeMap`
- `int group`
- `Attitude> groupMap`
- `Attitude> groupMap`
- `return groupMap`
- `int index`
- `String key`
- `Attitude>[] map`
- `Attitude>[] map`
- `return null`
- `return null`
- `return null`
- `Set<String> set`
- `String targetId`

#### Methods / Constructors

- **method** `void addAttitudeGroup(@Nonnull ItemAttitudeGroup group)`  
  _private_
- **method** `void addAttitudeGroups(@Nonnull Map<String, ItemAttitudeGroup> groups)`  
  _public_
- **method** `ItemAttitudeMap build()`  
  _public_
- **ctor** `createGroupMap(group)`
- **ctor** `createGroupMap(group)`
- **method** `Attitude> createGroupMap(@Nonnull ItemAttitudeGroup group)`
- **ctor** `for(Attitude attitude : Attitude.VALUES)`
- **ctor** `for(String item : group)`
- **ctor** `get(targetId)`
- **method** `Attitude getAttitude(@Nonnull NPCEntity parent, @Nullable ItemStack item)`  
  _public_
- **method** `int getAttitudeGroupCount()`  
  _public_
- **ctor** `getId()`
- **ctor** `getIndex(key)`
- **ctor** `getItemAttitudeGroup()`
- **ctor** `getItemId()`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `private ItemAttitudeMap(Map<String, Attitude>[] map)`
- **method** `new ItemAttitudeMap(this.map)`
- **method** `void putGroups(@Nullable String[] group, Attitude targetAttitude, @Nonnull HashMap<String, Attitude> targetMap)`  
  _static_
- **method** `void updateAttitudeGroup(int id, @Nonnull ItemAttitudeGroup group)`  
  _public_

### class `Builder`

```java
static class Builder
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

