# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderLoadCommand.java`

## Types

### class `WorldPathBuilderLoadCommand`

```java
class WorldPathBuilderLoadCommand extends AbstractPlayerCommand /* */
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

