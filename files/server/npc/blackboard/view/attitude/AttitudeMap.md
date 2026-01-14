# server/npc/blackboard/view/attitude/AttitudeMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/attitude/AttitudeMap.java`

## Types

### class `AttitudeMap`

```java
public class AttitudeMap
```

#### Fields

- `Int2ObjectMap<Attitude> attitudeMap`
- `Int2ObjectMap<Attitude> groupMap`
- `Int2ObjectOpenHashMap<Attitude> groupMap`
- `int index`
- `int index`
- `String key`
- `Int2ObjectMap<Attitude>[] map`  
  _final_
- `Int2ObjectMap<Attitude>[] map`  
  _final_
- `NPCEntity npc`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `TagSetPlugin.TagSetLookup npcGroups`
- `return null`
- `return null`
- `return null`
- `Player> PLAYER_COMPONENT_TYPE`
- `IntSet set`

#### Methods / Constructors

- **method** `void addAttitudeGroup(@Nonnull AttitudeGroup group)`  
  _private_
- **method** `void addAttitudeGroups(@Nonnull Map<String, AttitudeGroup> groups)`  
  _public_
- **method** `private AttitudeMap(Int2ObjectMap<Attitude>[] map)`
- **method** `new AttitudeMap(this.map)`
- **method** `AttitudeMap build()`  
  _public_
- **ctor** `createGroupMap(group)`
- **ctor** `createGroupMap(group)`
- **method** `Int2ObjectMap<Attitude> createGroupMap(@Nonnull AttitudeGroup group)`  
  _static_
- **ctor** `for(Attitude attitude : Attitude.VALUES)`
- **ctor** `for(String item : group)`
- **ctor** `get(targetId)`
- **ctor** `get(NPCGroup.class)`
- **method** `Attitude getAttitude(@Nonnull Role role, @Nonnull Ref<EntityStore> target, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getAttitudeGroup()`
- **method** `int getAttitudeGroupCount()`  
  _public_
- **ctor** `getComponent(target, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getId()`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(item)`
- **ctor** `getPlayerGroupID()`
- **ctor** `getRoleIndex()`
- **ctor** `getSet(index)`
- **ctor** `if(npc != null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `log("Creating attitude groups: NPC Group '%s' does not exist in attitude group '%s'!", item, attitudeGroup)`
- **method** `void putGroups(String attitudeGroup, @Nonnull TagSetPlugin.TagSetLookup npcGroupLookup, @Nullable String[] group, Attitude targetAttitude, @Nonnull Int2ObjectMap<Attitude> targetMap)`  
  _static_
- **ctor** `trim()`
- **method** `void updateAttitudeGroup(int id, @Nonnull AttitudeGroup group)`  
  _public_

### class `Builder`

```java
static class Builder
```

#### Fields

- `Int2ObjectOpenHashMap<Attitude> groupMap`
- `int index`
- `int index`
- `String key`
- `Int2ObjectMap<Attitude>[] map`  
  _final_
- `TagSetPlugin.TagSetLookup npcGroups`
- `IntSet set`

#### Methods / Constructors

- **method** `void addAttitudeGroup(@Nonnull AttitudeGroup group)`  
  _private_
- **method** `void addAttitudeGroups(@Nonnull Map<String, AttitudeGroup> groups)`  
  _public_
- **method** `new AttitudeMap(this.map)`
- **method** `AttitudeMap build()`  
  _public_
- **ctor** `createGroupMap(group)`
- **method** `Int2ObjectMap<Attitude> createGroupMap(@Nonnull AttitudeGroup group)`  
  _static_
- **ctor** `for(Attitude attitude : Attitude.VALUES)`
- **ctor** `for(String item : group)`
- **ctor** `get(NPCGroup.class)`
- **ctor** `getId()`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(item)`
- **ctor** `getSet(index)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `log("Creating attitude groups: NPC Group '%s' does not exist in attitude group '%s'!", item, attitudeGroup)`
- **method** `void putGroups(String attitudeGroup, @Nonnull TagSetPlugin.TagSetLookup npcGroupLookup, @Nullable String[] group, Attitude targetAttitude, @Nonnull Int2ObjectMap<Attitude> targetMap)`  
  _static_
- **ctor** `trim()`

