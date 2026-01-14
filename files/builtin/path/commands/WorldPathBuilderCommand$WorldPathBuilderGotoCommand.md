# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderGotoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderGotoCommand.java`

## Types

### class `WorldPathBuilderGotoCommand`

```java
class WorldPathBuilderGotoCommand extends AbstractPlayerCommand /* */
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

