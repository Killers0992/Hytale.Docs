# builtin/path/commands/WorldPathBuilderCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand.java`

## Types

### class `WorldPathBuilderCommand`

```java
public class WorldPathBuilderCommand extends AbstractCommandCollection /* */
```

#### Fields

- `ScheduledFuture[] arrayOfScheduledFuture`
- `WorldPathBuilder builder`
- `WorldPathBuilder builder`
- `WorldPathBuilder builder`
- `WorldPathBuilder builder`
- `WorldPathBuilder builder`
- `WorldPathBuilder builder`
- `return builder`
- `WorldPathBuilder builder`
- `return builder`
- `return builder`
- `CompletableFuture<Void> future`
- `int index`
- `Integer index`
- `int index`
- `OptionalArg<Integer> indexArg`  
  _final_
- `RequiredArg<Integer> indexArg`  
  _final_
- `RequiredArg<Integer> indexArg`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_NO_POINTS_DEFINED`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_POINT_ADDED`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_POINT_SET`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_POINTS_CLEARED`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_SAVED`  
  _final_
- `String name`
- `String name`
- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `RequiredArg<String> nameArg`  
  _final_
- `return null`
- `WorldPath path`
- `Transform transform`
- `Transform transform`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `UUIDComponent uuidComponent`
- `ObjectArrayList<Transform> waypoints`
- `WorldPath worldPath`
- `WorldPath worldPath`
- `WorldPath worldPath`
- `WorldPath worldPath`
- `WorldPathBuilder worldPath`
- `WorldPathConfig worldPathConfig`

#### Methods / Constructors

- **ctor** `add(transform)`
- **ctor** `cancel(false)`
- **ctor** `clear()`
- **ctor** `clone()`
- **ctor** `complete(null)`
- **method** `WorldPathBuilder createBuilder(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nullable WorldPath existing)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getBuilder(ref, store)`
- **ctor** `getBuilder(ref, store)`
- **ctor** `getBuilder(ref, store)`
- **ctor** `getBuilder(ref, store)`
- **ctor** `getBuilder(ref, store)`
- **method** `WorldPathBuilder getBuilder(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `WorldPathBuilder getOrCreateBuilder(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `getPath(name)`
- **ctor** `getPath()`
- **ctor** `getPath()`
- **ctor** `getPath()`
- **ctor** `getWorldPathConfig()`
- **ctor** `if(worldPath == null)`
- **ctor** `if(transform == null)`
- **ctor** `if(existing == null)`
- **ctor** `if(worldPath != null)`
- **ctor** `intValue()`
- **method** `WorldPathBuilder putBuilder(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WorldPathBuilder builder)`  
  _static_
- **ctor** `putPath(worldPath)`
- **ctor** `remove(index)`
- **ctor** `removeBuilder(ref, store)`
- **ctor** `removeBuilder(ref, store)`
- **method** `WorldPath removeBuilder(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `removeFirst()`
- **ctor** `save(world)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_POINTS_CLEARED)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_POINT_ADDED)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_POINT_SET)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_NO_POINTS_DEFINED)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_SAVED)`
- **ctor** `super("builder", "server.commands.worldpath.builder.desc")`
- **ctor** `super("stop", "server.commands.worldpath.builder.stop.desc")`
- **ctor** `super("load", "server.commands.worldpath.builder.load.desc")`
- **ctor** `super("simulate", "server.commands.worldpath.builder.simulate.desc")`
- **ctor** `super("clear", "server.commands.worldpath.builder.clear.desc")`
- **ctor** `super("add", "server.commands.worldpath.builder.add.desc")`
- **ctor** `super("set", "server.commands.worldpath.builder.set.desc")`
- **ctor** `super("goto", "server.commands.worldpath.builder.goto.desc")`
- **ctor** `super("remove", "server.commands.worldpath.builder.remove.desc")`
- **ctor** `super("save", "server.commands.worldpath.builder.save.desc")`
- **ctor** `translation("server.universe.worldpath.pointsCleared")`
- **ctor** `translation("server.universe.worldpath.pointAdded")`
- **ctor** `translation("server.universe.worldpath.pointSet")`
- **ctor** `translation("server.universe.worldpath.noPointsDefined")`
- **ctor** `translation("server.universe.worldpath.saved")`
- **method** `new WorldPathBuilder()`
- **method** `public WorldPathBuilderAddCommand()`
- **method** `public WorldPathBuilderClearCommand()`
- **method** `public WorldPathBuilderCommand()`
- **method** `public WorldPathBuilderGotoCommand()`
- **method** `public WorldPathBuilderLoadCommand()`
- **method** `public WorldPathBuilderRemoveCommand()`
- **method** `public WorldPathBuilderSaveCommand()`
- **method** `public WorldPathBuilderSetCommand()`
- **method** `public WorldPathBuilderSimulateCommand()`
- **method** `public WorldPathBuilderStopCommand()`

### class `WorldPathBuilderStopCommand`

```java
static class WorldPathBuilderStopCommand extends AbstractPlayerCommand /* */
```

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `removeBuilder(ref, store)`
- **ctor** `super("stop", "server.commands.worldpath.builder.stop.desc")`
- **method** `public WorldPathBuilderStopCommand()`

### class `WorldPathBuilderLoadCommand`

```java
static class WorldPathBuilderLoadCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `WorldPath worldPath`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPath(name)`
- **ctor** `if(worldPath == null)`
- **ctor** `super("load", "server.commands.worldpath.builder.load.desc")`
- **method** `public WorldPathBuilderLoadCommand()`

### class `WorldPathBuilderSimulateCommand`

```java
static class WorldPathBuilderSimulateCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `ScheduledFuture[] arrayOfScheduledFuture`
- `WorldPathBuilder builder`
- `CompletableFuture<Void> future`
- `Transform transform`
- `ObjectArrayList<Transform> waypoints`

#### Methods / Constructors

- **ctor** `cancel(false)`
- **ctor** `complete(null)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBuilder(ref, store)`
- **ctor** `if(transform == null)`
- **ctor** `removeFirst()`
- **ctor** `super("simulate", "server.commands.worldpath.builder.simulate.desc")`
- **method** `public WorldPathBuilderSimulateCommand()`

### class `WorldPathBuilderClearCommand`

```java
static class WorldPathBuilderClearCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `WorldPathBuilder builder`
- `Message MESSAGE_UNIVERSE_WORLD_PATH_POINTS_CLEARED`  
  _final_

#### Methods / Constructors

- **ctor** `clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBuilder(ref, store)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_POINTS_CLEARED)`
- **ctor** `super("clear", "server.commands.worldpath.builder.clear.desc")`
- **ctor** `translation("server.universe.worldpath.pointsCleared")`
- **method** `public WorldPathBuilderClearCommand()`

### class `WorldPathBuilderAddCommand`

```java
static class WorldPathBuilderAddCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_UNIVERSE_WORLD_PATH_POINT_ADDED`  
  _final_
- `Transform transform`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `add(transform)`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_POINT_ADDED)`
- **ctor** `super("add", "server.commands.worldpath.builder.add.desc")`
- **ctor** `translation("server.universe.worldpath.pointAdded")`
- **method** `public WorldPathBuilderAddCommand()`

### class `WorldPathBuilderSetCommand`

```java
static class WorldPathBuilderSetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `WorldPathBuilder builder`
- `int index`
- `OptionalArg<Integer> indexArg`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_POINT_SET`  
  _final_
- `TransformComponent transformComponent`
- `WorldPath worldPath`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBuilder(ref, store)`
- **ctor** `getPath()`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_POINT_SET)`
- **ctor** `super("set", "server.commands.worldpath.builder.set.desc")`
- **ctor** `translation("server.universe.worldpath.pointSet")`
- **method** `public WorldPathBuilderSetCommand()`

### class `WorldPathBuilderGotoCommand`

```java
static class WorldPathBuilderGotoCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `WorldPathBuilder builder`
- `Integer index`
- `RequiredArg<Integer> indexArg`  
  _final_
- `WorldPath worldPath`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getBuilder(ref, store)`
- **ctor** `getPath()`
- **ctor** `super("goto", "server.commands.worldpath.builder.goto.desc")`
- **method** `public WorldPathBuilderGotoCommand()`

### class `WorldPathBuilderRemoveCommand`

```java
static class WorldPathBuilderRemoveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `WorldPathBuilder builder`
- `int index`
- `RequiredArg<Integer> indexArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBuilder(ref, store)`
- **ctor** `intValue()`
- **ctor** `remove(index)`
- **ctor** `super("remove", "server.commands.worldpath.builder.remove.desc")`
- **method** `public WorldPathBuilderRemoveCommand()`

### class `WorldPathBuilderSaveCommand`

```java
static class WorldPathBuilderSaveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_UNIVERSE_WORLD_PATH_NO_POINTS_DEFINED`  
  _final_
- `Message MESSAGE_UNIVERSE_WORLD_PATH_SAVED`  
  _final_
- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `WorldPath path`
- `WorldPath worldPath`
- `WorldPathConfig worldPathConfig`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getWorldPathConfig()`
- **ctor** `putPath(worldPath)`
- **ctor** `removeBuilder(ref, store)`
- **ctor** `save(world)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_NO_POINTS_DEFINED)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_WORLD_PATH_SAVED)`
- **ctor** `super("save", "server.commands.worldpath.builder.save.desc")`
- **ctor** `translation("server.universe.worldpath.noPointsDefined")`
- **ctor** `translation("server.universe.worldpath.saved")`
- **method** `public WorldPathBuilderSaveCommand()`

