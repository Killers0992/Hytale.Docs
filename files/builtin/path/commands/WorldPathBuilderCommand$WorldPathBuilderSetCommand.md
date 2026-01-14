# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderSetCommand.java`

## Types

### class `WorldPathBuilderSetCommand`

```java
class WorldPathBuilderSetCommand extends AbstractPlayerCommand /* */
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

