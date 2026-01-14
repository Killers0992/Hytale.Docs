# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderSaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderSaveCommand.java`

## Types

### class `WorldPathBuilderSaveCommand`

```java
class WorldPathBuilderSaveCommand extends AbstractPlayerCommand /* */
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

