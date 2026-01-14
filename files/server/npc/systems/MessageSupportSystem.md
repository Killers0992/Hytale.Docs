# server/npc/systems/MessageSupportSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/MessageSupportSystem.java`

## Types

### class `MessageSupportSystem`

```java
abstract class MessageSupportSystem extends MessageSupport> /* */ extends SteppableTickingSystem /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `NPCMessage[] messageSlots`
- `MessageSupport messageSupport`
- `T> messageSupportComponentType`

#### Methods / Constructors

- **method** `public BeaconSystem(@Nonnull ComponentType<EntityStore, BeaconSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `deactivate()`
- **ctor** `for(NPCMessage slot : messageSlots)`
- **ctor** `getComponent(index, this.messageSupportComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getMessageSlots()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public MessageSupportSystem(@Nonnull ComponentType<EntityStore, T> messageSupportComponentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **method** `public NPCBlockEventSystem(@Nonnull ComponentType<EntityStore, NPCBlockEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **method** `public NPCEntityEventSystem(@Nonnull ComponentType<EntityStore, NPCEntityEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **method** `public PlayerBlockEventSystem(@Nonnull ComponentType<EntityStore, PlayerBlockEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **method** `public PlayerEntityEventSystem(@Nonnull ComponentType<EntityStore, PlayerEntityEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `super(componentType, dependencies)`
- **ctor** `super(componentType, dependencies)`
- **ctor** `super(componentType, dependencies)`
- **ctor** `super(componentType, dependencies)`
- **ctor** `super(componentType, dependencies)`

### class `BeaconSystem`

```java
static class BeaconSystem extends MessageSupportSystem<BeaconSupport> /* */
```

#### Methods / Constructors

- **method** `public BeaconSystem(@Nonnull ComponentType<EntityStore, BeaconSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `super(componentType, dependencies)`

### class `NPCBlockEventSystem`

```java
static class NPCBlockEventSystem extends MessageSupportSystem<NPCBlockEventSupport> /* */
```

#### Methods / Constructors

- **method** `public NPCBlockEventSystem(@Nonnull ComponentType<EntityStore, NPCBlockEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `super(componentType, dependencies)`

### class `PlayerBlockEventSystem`

```java
static class PlayerBlockEventSystem extends MessageSupportSystem<PlayerBlockEventSupport> /* */
```

#### Methods / Constructors

- **method** `public PlayerBlockEventSystem(@Nonnull ComponentType<EntityStore, PlayerBlockEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `super(componentType, dependencies)`

### class `NPCEntityEventSystem`

```java
static class NPCEntityEventSystem extends MessageSupportSystem<NPCEntityEventSupport> /* */
```

#### Methods / Constructors

- **method** `public NPCEntityEventSystem(@Nonnull ComponentType<EntityStore, NPCEntityEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `super(componentType, dependencies)`

### class `PlayerEntityEventSystem`

```java
static class PlayerEntityEventSystem extends MessageSupportSystem<PlayerEntityEventSupport> /* */
```

#### Methods / Constructors

- **method** `public PlayerEntityEventSystem(@Nonnull ComponentType<EntityStore, PlayerEntityEventSupport> componentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `super(componentType, dependencies)`

