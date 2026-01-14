# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderClearCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderClearCommand.java`

## Types

### class `WorldPathBuilderClearCommand`

```java
class WorldPathBuilderClearCommand extends AbstractPlayerCommand /* */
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

