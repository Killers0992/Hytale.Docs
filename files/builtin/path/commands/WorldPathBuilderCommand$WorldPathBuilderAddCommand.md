# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderAddCommand.java`

## Types

### class `WorldPathBuilderAddCommand`

```java
class WorldPathBuilderAddCommand extends AbstractPlayerCommand /* */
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

