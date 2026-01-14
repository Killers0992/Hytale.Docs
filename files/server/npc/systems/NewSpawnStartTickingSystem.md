# server/npc/systems/NewSpawnStartTickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NewSpawnStartTickingSystem.java`

## Types

### class `NewSpawnStartTickingSystem`

```java
public class NewSpawnStartTickingSystem extends TickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `NonTicking<EntityStore>> nonTickingComponentType`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `ObjectList<Ref<EntityStore>> queue`
- `ObjectList<Ref<EntityStore>> queue`  
  _final_
- `QueueResource queue`
- `return queue`
- `QueueResource> queueResourceType`
- `Ref<EntityStore> reference`

#### Methods / Constructors

- **ctor** `add(reference)`
- **ctor** `addAll(this.queue)`
- **ctor** `clear()`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = queue.iterator()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getNewSpawnStartTickingQueueResourceType()`
- **ctor** `getNonTickingComponentType()`
- **method** `QueueResource> getResourceType()`
- **ctor** `hasNext()`
- **method** `public NewSpawnStartTickingSystem(@Nonnull ResourceType<EntityStore, QueueResource> queueResourceType)`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **method** `void queueNewSpawn(@Nonnull Ref<EntityStore> reference, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `new QueueResource()`
- **ctor** `removeComponent(reference, this.nonTickingComponentType)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_

### class `QueueResource`

```java
static class QueueResource implements Resource<EntityStore> /* */
```

#### Fields

- `ObjectList<Ref<EntityStore>> queue`  
  _final_
- `QueueResource queue`
- `return queue`

#### Methods / Constructors

- **ctor** `addAll(this.queue)`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `getNewSpawnStartTickingQueueResourceType()`
- **method** `QueueResource> getResourceType()`
- **method** `new ObjectArrayList()`
- **method** `new QueueResource()`

