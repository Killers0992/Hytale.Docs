# server/core/entity/group/EntityGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/group/EntityGroup.java`

## Types

### class `EntityGroup`

```java
public class EntityGroup implements Component<EntityStore>
```

#### Fields

- `boolean dissolved`  
  _private_
- `EntityGroup group`
- `return group`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `Ref<EntityStore> leaderRef`  
  _private_
- `Ref<EntityStore> member`
- `Ref<EntityStore> member`
- `Ref<EntityStore> member`
- `Ref<EntityStore> member`
- `Ref<EntityStore> member`
- `return member`
- `List<Ref<EntityStore>> memberList`  
  _final_
- `Set<Ref<EntityStore>> memberSet`  
  _final_
- `return null`

#### Methods / Constructors

- **ctor** `accept(member, sender, arg)`
- **ctor** `accept(member, sender, t, v)`
- **ctor** `accept(value, member, sender, t)`
- **ctor** `accept(i, member, t)`
- **method** `void add(@Nonnull Ref<EntityStore> reference)`  
  _public_
- **ctor** `add(reference)`
- **ctor** `addAll(this.memberSet)`
- **ctor** `addAll(this.memberList)`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new EntityGroup()`
- **ctor** `for(int i = 0; i < this.memberList.size()`
- **ctor** `for(int i = 0; i < this.memberList.size()`
- **ctor** `for(int i = 0; i < this.memberList.size()`
- **ctor** `for(int i = 0; i < this.memberList.size()`
- **ctor** `for(int i = 0; i < this.memberList.size()`
- **ctor** `forEachMember(consumer, sender, arg, this.leaderRef)`
- **ctor** `forEachMember(consumer, sender, arg, sender)`
- **method** `void forEachMember(@Nonnull TriConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T arg)`
- **method** `void forEachMember(@Nonnull TriConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T arg, Ref<EntityStore> excludeReference)`
- **ctor** `forEachMember(consumer, sender, t, v, this.leaderRef)`
- **ctor** `forEachMember(consumer, sender, t, v, sender)`
- **method** `void forEachMember(@Nonnull QuadConsumer<Ref<EntityStore>, Ref<EntityStore>, T, V> consumer, Ref<EntityStore> sender, T t, V v)`
- **method** `void forEachMember(@Nonnull QuadConsumer<Ref<EntityStore>, Ref<EntityStore>, T, V> consumer, Ref<EntityStore> sender, T t, V v, Ref<EntityStore> excludeReference)`
- **ctor** `forEachMember(consumer, sender, t, value, this.leaderRef)`
- **ctor** `forEachMember(consumer, sender, t, value, sender)`
- **method** `void forEachMember(@Nonnull IntTriObjectConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T t, int value)`
- **method** `void forEachMember(@Nonnull IntTriObjectConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T t, int value, Ref<EntityStore> excludeReference)`
- **method** `void forEachMember(@Nonnull IntBiObjectConsumer<Ref<EntityStore>, T> consumer, T t)`
- **method** `void forEachMemberExcludingLeader(@Nonnull TriConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T arg)`
- **method** `void forEachMemberExcludingLeader(@Nonnull QuadConsumer<Ref<EntityStore>, Ref<EntityStore>, T, V> consumer, Ref<EntityStore> sender, T t, V v)`
- **method** `void forEachMemberExcludingLeader(@Nonnull IntTriObjectConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T t, int value)`
- **method** `void forEachMemberExcludingSelf(@Nonnull TriConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, Ref<EntityStore> sender, T arg)`
- **method** `void forEachMemberExcludingSelf(@Nonnull QuadConsumer<Ref<EntityStore>, Ref<EntityStore>, T, V> consumer, Ref<EntityStore> sender, T t, V v)`
- **method** `void forEachMemberExcludingSelf(@Nonnull IntTriObjectConsumer<Ref<EntityStore>, Ref<EntityStore>, T> consumer, @Nonnull Ref<EntityStore> sender, T t, int value)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **method** `EntityGroup> getComponentType()`
- **ctor** `getEntityGroupComponentType()`
- **method** `Ref<EntityStore> getFirst()`  
  _public_
- **method** `Ref<EntityStore> getLeaderRef()`  
  _public_
- **method** `List<Ref<EntityStore>> getMemberList()`  
  _public_
- **method** `boolean isDissolved()`  
  _public_
- **method** `boolean isMember(Ref<EntityStore> reference)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `void remove(@Nonnull Ref<EntityStore> reference)`  
  _public_
- **ctor** `remove(reference)`
- **method** `void setDissolved(boolean dissolved)`  
  _public_
- **method** `void setLeaderRef(@Nonnull Ref<EntityStore> leaderRef)`  
  _public_
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **method** `Ref<EntityStore> testMembers(@Nonnull Predicate<Ref<EntityStore>> predicate, boolean skipLeader)`  
  _public_
- **method** `String toString()`  
  _public_

