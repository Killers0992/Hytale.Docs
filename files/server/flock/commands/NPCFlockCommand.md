# server/flock/commands/NPCFlockCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/commands/NPCFlockCommand.java`

## Types

### class `NPCFlockCommand`

```java
public class NPCFlockCommand extends AbstractCommandCollection /* */
```

#### Fields

- `int count`
- `int count`
- `int count`
- `return count`
- `float ENTITY_IN_VIEW_ANGLE`  
  _final_
- `double ENTITY_IN_VIEW_DISTANCE`  
  _final_
- `int ENTITY_IN_VIEW_HEIGHT`  
  _final_
- `Vector3d entityPosition`
- `Vector3d entityPosition`
- `Ref<EntityStore> entityRef`
- `TransformComponent entityTransformComponent`
- `TransformComponent entityTransformComponent`
- `return false`
- `return false`
- `return false`
- `Ref<EntityStore> flockReference`
- `Vector3f headRotation`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `HeadRotation headRotationComponent`
- `float lookYaw`
- `float lookYaw`
- `Message MESSAGE_COMMANDS_NPC_FLOCK_FAILED_LEAVE_FLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_NPC_FLOCK_LEFT_FLOCK`  
  _final_
- `NPCEntity> npcComponentType`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `Vector3d position`
- `Vector3d position`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `String status`
- `boolean success`
- `NPCEntity targetNpcComponent`
- `Ref<EntityStore> targetRef`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `TransformComponent> transformComponentType`
- `return true`
- `return true`
- `return true`
- `return true`
- `double x`
- `double x`
- `double y`
- `double y`
- `double z`
- `double z`

#### Methods / Constructors

- **method** `boolean anyEntityInViewCone(@Nonnull Ref<EntityStore> playerReference, @Nonnull Store<EntityStore> store, @Nonnull Predicate<Ref<EntityStore>> predicate)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **method** `int forNpcEntitiesInViewCone(@Nonnull Ref<EntityStore> playerReference, @Nonnull Store<EntityStore> store, @Nonnull BiPredicate<Ref<EntityStore>, NPCEntity> predicate)`  
  _static_
- **ctor** `getComponent(playerReference, transformComponentType)`
- **ctor** `getComponent(targetRef, npcComponentType)`
- **ctor** `getComponent(targetRef, transformComponentType)`
- **ctor** `getComponent(playerReference, transformComponentType)`
- **ctor** `getComponent(entityRef, transformComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getY()`
- **ctor** `getYaw()`
- **ctor** `getYaw()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **method** `public GrabCommand()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(membership == null)`
- **ctor** `if(flockReference == null)`
- **ctor** `if(flockReference != null)`
- **ctor** `if(!success)`
- **ctor** `join(ref, flockReference, store)`
- **ctor** `join(targetRef, flockReference, store)`
- **ctor** `join(ref, flockReference, store)`
- **method** `public JoinCommand()`
- **method** `public LeaveCommand()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `public NPCFlockCommand()`
- **method** `public PlayerLeaveCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_FLOCK_LEFT_FLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_FLOCK_FAILED_LEAVE_FLOCK)`
- **ctor** `super("flock", "server.commands.npc.flock.desc")`
- **ctor** `super("leave", "server.commands.npc.flock.leave.desc")`
- **ctor** `super("grab", "server.commands.npc.flock.grab.desc")`
- **ctor** `super("join", "server.commands.npc.flock.join.desc")`
- **ctor** `super("playerleave", "server.commands.npc.flock.playerleave.desc")`
- **ctor** `translation("server.commands.npc.flock.leftFlock")`
- **ctor** `translation("server.commands.npc.flock.failedLeaveFlock")`

### class `LeaveCommand`

```java
static class LeaveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int count`
- `return true`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public LeaveCommand()`
- **ctor** `super("leave", "server.commands.npc.flock.leave.desc")`

### class `GrabCommand`

```java
static class GrabCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int count`
- `return false`
- `Ref<EntityStore> flockReference`
- `return true`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public GrabCommand()`
- **ctor** `if(membership == null)`
- **ctor** `if(flockReference == null)`
- **ctor** `join(ref, flockReference, store)`
- **ctor** `join(targetRef, flockReference, store)`
- **ctor** `super("grab", "server.commands.npc.flock.grab.desc")`

### class `JoinCommand`

```java
static class JoinCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `return false`
- `String status`
- `boolean success`
- `return true`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `if(flockReference != null)`
- **ctor** `if(!success)`
- **ctor** `join(ref, flockReference, store)`
- **method** `public JoinCommand()`
- **ctor** `super("join", "server.commands.npc.flock.join.desc")`

### class `PlayerLeaveCommand`

```java
static class PlayerLeaveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_NPC_FLOCK_FAILED_LEAVE_FLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_NPC_FLOCK_LEFT_FLOCK`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public PlayerLeaveCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_FLOCK_LEFT_FLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_FLOCK_FAILED_LEAVE_FLOCK)`
- **ctor** `super("playerleave", "server.commands.npc.flock.playerleave.desc")`
- **ctor** `translation("server.commands.npc.flock.leftFlock")`
- **ctor** `translation("server.commands.npc.flock.failedLeaveFlock")`

