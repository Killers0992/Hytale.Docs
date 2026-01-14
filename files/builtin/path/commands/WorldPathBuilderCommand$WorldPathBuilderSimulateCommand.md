# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderSimulateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderSimulateCommand.java`

## Types

### class `WorldPathBuilderSimulateCommand`

```java
class WorldPathBuilderSimulateCommand extends AbstractPlayerCommand /* */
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

